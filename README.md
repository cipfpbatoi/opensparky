# DGX Spark: vLLM + LiteLLM + Open WebUI, amb API centralitzada i Tika

Desplegament ARM64 per a DGX Spark amb:

- vLLM com a motor d'inferència (un servidor OpenAI-compatible per model), GPU NVIDIA compartida;
- LiteLLM com a gateway central: unifica models, claus (usuàries/aplicacions) i pressupostos en una única API OpenAI-compatible, amb estat en PostgreSQL;
- Open WebUI com a client més de LiteLLM (ja no parla amb el motor d'inferència directament ni gestiona les seues pròpies claus API);
- PostgreSQL+pgvector com a base compartida: base d'Open WebUI (usuaris, xats, vectors) i base de LiteLLM (claus, usuaris, pressupostos, logs), en rols separats;
- Apache Tika disponible internament per a l'extracció de contingut de documents que fa servir Open WebUI;
- volums nous `dgx_openwebui_data`, `dgx_postgres_data` i una caché per vLLM (`dgx_vllm_*_cache`, regenerable, no es fa còpia);
- contenidors no privilegiats i sense capacitats Linux addicionals.

## Arquitectura

```text
Clients API / navegador
          │
       HTTPS 443
          │
        Caddy (dos subdominis, mateixa CA interna)
          │
   ┌──────┴───────────────────────┐
   │                               │
spark-6169.cipfpbatoi.lan   api.spark-6169.cipfpbatoi.lan
   │                               │
127.0.0.1:3000                127.0.0.1:4000
   │                               │
Open WebUI                     LiteLLM ── claus virtuals, usuaris, pressupostos
   │  (client OpenAI-compatible)   │        (gateway central de models)
   │                               │
   └──────────┬────────────────────┘
              │
        xarxa Docker (ai_backend)
              │
   ┌──────────┼──────────┬─────────────┬──────────────────┬──────────────┬───────────────┐
   │          │          │             │                  │              │               │
postgres:5432 tika:9998  vllm-embeddings vllm-reasoning   vllm-reasoning-lite vllm-cyberlab vllm-coding
(openwebui +  (extracció (bge-m3,      (gpt-oss:120b)   (gpt-oss:20b)   (qwen3.8-cyber, (qwen3-coder-next,
 litellm,     documental) sempre actiu)     │                  │        perfil cyberlab)  perfil coding)
 sense port)                   └──────────────┴──────────────────┴──────────────┴───────────────┘
   │                                            GPU NVIDIA compartida (normalment 1-2 actius a la vegada)
dgx_postgres_data
```

Cap servei d'inferència (vLLM) ni la base de dades es publica fora de la xarxa Docker. Només Open WebUI i LiteLLM tenen una publicació en `127.0.0.1` per a administració/proves locals, a més del que exposa Caddy per HTTPS.

## Per què LiteLLM davant de vLLM (i no Open WebUI)

- Un únic lloc per crear/revocar claus i assignar pressupostos, per usuari o aplicació, independentment de si el client és Open WebUI, un script o una integració futura.
- Els clients no necessiten conèixer quin `vllm-*` serveix quin model: LiteLLM exposa un únic catàleg (`bge-m3`, i segons quin estiga actiu, `gpt-oss-20b`, `gpt-oss-120b`, `qwen3-coder-next` o `qwen3.8-cyber`) sobre una única API OpenAI-compatible.
- Prepara separar peces en el futur (p. ex. moure `vllm-reasoning` a una altra màquina) sense tocar els clients: només caldria canviar `api_base` en `litellm/config.yaml`.

Per això Open WebUI ja **no** gestiona claus API pròpies (`ENABLE_API_KEYS` i relacionades s'han eliminat: eren la via d'accés extern quan Open WebUI parlava directament amb Ollama; ara eixa via és LiteLLM).

## vLLM: un servidor per model

Cada model corre en el seu propi contenidor vLLM (`vllm-embeddings`, `vllm-reasoning-lite`, `vllm-reasoning`, `vllm-coding`, `vllm-cyberlab`, `vllm-qwen4`), tots compartint la mateixa GPU. Això és deliberat: vLLM no barreja models totalment diferents en un mateix procés, i mantindre'ls separats permet aturar-ne un (per exemple `vllm-coding`) sense afectar els altres.

**Memòria unificada compartida.** La DGX Spark reparteix memòria entre CPU, sistema operatiu i GPU. `VLLM_*_GPU_MEM_UTIL` reserva un percentatge de la memòria de GPU per procés; abans d'arrancar-ne diversos alhora, comprova que la suma (més marge per al sistema) no supere el total físic. `vllm-embeddings` (`bge-m3`, 0.10) és l'únic sempre actiu. Els altres cinc es reparteixen l'espai que queda i normalment només n'hi ha un o dos actius alhora: `vllm-reasoning` (`gpt-oss-120b`, 0.65, **parat ara mateix** — vegeu "Prova temporal amb Qwen4" més avall), `vllm-reasoning-lite` (`gpt-oss-20b`, 0.20, sense profile — un `docker compose up -d` genèric el torna a arrancar encara que l'hages parat manualment), `vllm-cyberlab` (`qwen3.8-cyber`, 0.65, perfil `cyberlab`), `vllm-coding` (`qwen3-coder-next`, 0.75, perfil `coding`) i `vllm-qwen4` (`batoi-model`, 0.75, sense profile, **actiu ara mateix** en substitució de `vllm-reasoning`). Cap parella que sume per damunt d'~1,0 no pot anar alhora (per exemple `gpt-oss-120b` + `vllm-cyberlab` = 1,30, o `vllm-coding` + qualsevol dels altres dos grans). Consulta `litellm/config.yaml` per veure quin és el model actiu en cada moment (els altres queden comentats).

### Prova temporal amb Qwen4 (`vllm-qwen4` / `batoi-model`)

Des del 2026-12-10, `vllm-qwen4` serveix `Qwen/Qwen4-35B-A3B-FP8` (MoE: 35B paràmetres totals, ~3B actius per token — és el total, no l'actiu, el que determina la memòria) amb **suport de visió**, com a prova abans de decidir si substituïx `vllm-reasoning` de manera permanent. Arquitectura híbrida: de cada 4 capes, 3 són Gated DeltaNet (atenció lineal, estat de mida fixa — no escala amb el context) i només 1 és atenció completa/sparse (l'única que sí escala en memòria amb el context, segons el [blog oficial de vLLM](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)).

- **L'alias `gpt-oss-120b` de LiteLLM apunta temporalment a `vllm-qwen4`**, NO a `vllm-reasoning` (parat per fer lloc de memòria GPU), perquè les apps que ja demanen eixe nom (incloent la integració amb l'app de Laravel) seguisquen funcionant mentre es prova. El model també està disponible amb el seu propi nom, `batoi-model`. Per revertir: para `vllm-qwen4`, descomenta el bloc original de `gpt-oss-120b` → `vllm-reasoning` en `litellm/config.yaml`, i torna a arrancar `vllm-reasoning`.
- **Necessita driver NVIDIA amb CUDA 13.2** per al codificador de visió — verificat 2026-12-10 amb `nvidia-driver-580-open` 580.196.07 a la DGX Spark.
- La imatge day-0 `vllm/vllm-openai:qwen4` (pròpia, no la `VLLM_IMAGE`/`VLLM_VERSION` global de la resta de serveis `vllm-*`) encara no suporta NVFP4 per al KV cache en SM121/GB10: s'usa `--kv-cache-dtype=fp8` en compte.
- **Context**: el natiu del model és 1.048.576 tokens. Es va començar amb `VLLM_QWEN4_MAX_MODEL_LEN=131072` (copiat sense pensar d'altres models) i es va pujar a 262144 el 2026-12-16 — els logs d'arrancada ho confirmen amb marge de sobra (`GPU KV cache size: 1.563.366 tokens, Maximum concurrency for 262.144 tokens per request: 5.96x`, ~20GiB de memòria GPU encara lliures). Es pot pujar més quan calga sense canviar `GPU_MEM_UTIL`.

**Verificat el 2026-09-02 en esta DGX Spark concreta** amb `vllm/vllm-openai:v0.28.0` (build `linux/arm64` confirmada: `docker manifest inspect vllm/vllm-openai:v0.28.0`) i `ghcr.io/berriai/litellm-database:main-stable` (també `arm64`). Si canvies de versió, torna a comprovar-ho abans de desplegar.

**Problema conegut i ja resolt en `vllm-reasoning` i `vllm-reasoning-lite`: vocabulari "harmony" de gpt-oss.** `openai/gpt-oss-120b` i `openai/gpt-oss-20b` fan servir el format de resposta "harmony" d'OpenAI. El client Rust intern (`openai_harmony`) intenta baixar el seu fitxer de vocabulari des de `openaipublic.blob.core.windows.net` en arrancar, i eixe client falla en molts entorns — també reportat als playbooks oficials de DGX Spark ([NVIDIA/dgx-spark-playbooks#17](https://github.com/NVIDIA/dgx-spark-playbooks/issues/17)) — encara que la resta de xarxa (baixada del model des de HuggingFace, etc.) funcione perfectament. Sense això, el contenidor arranca i marca healthy, però `/v1/chat/completions` respon `500 error downloading or loading vocab file`.

La solució és pre-descarregar eixe fitxer amb el nom que espera la seua caché (SHA1 de la URL) dins del volum persistent de cada servei (`dgx_vllm_reasoning_cache` / `dgx_vllm_reasoning_lite_cache`), i apuntar-hi amb `TIKTOKEN_RS_CACHE_DIR` (ja configurat en `compose.yaml` per als dos). Si es recrea el volum des de zero, cal repetir-ho una vegada (canvia `vllm-reasoning` per `vllm-reasoning-lite` si és eixe el que has recreat):

```bash
docker compose exec vllm-reasoning python3 -c "
import hashlib, urllib.request, os
CACHE_DIR = '/home/vllm/.cache/tiktoken-rs-cache'
os.makedirs(CACHE_DIR, exist_ok=True)
for url in [
    'https://openaipublic.blob.core.windows.net/encodings/o200k_base.tiktoken',
    'https://openaipublic.blob.core.windows.net/encodings/cl100k_base.tiktoken',
]:
    dest = os.path.join(CACHE_DIR, hashlib.sha1(url.encode()).hexdigest())
    if not os.path.exists(dest):
        open(dest, 'wb').write(urllib.request.urlopen(url, timeout=30).read())
        print('baixat', dest)
"
docker compose restart vllm-reasoning
```

**El model de `vllm-coding`** és `Qwen/Qwen3-Coder-Next-FP8` per defecte (arquitectura `Qwen3NextForCausalLM`, MoE híbrida amb atenció lineal, ~80GB en disc en FP8 natiu — verificat 2026-09-17 que vLLM v0.29.0 la reconeix); canvia `VLLM_CODING_MODEL` si en vols un altre i ajusta `GPU_MEM_UTIL`/`MEMORY_LIMIT`/`CPUS` proporcionalment.

**Baixades molt lentes en repositoris amb emmagatzematge "Xet".** Alguns repos de HuggingFace (com `Qwen3-Coder-Next-FP8`) usen el seu sistema "Xet" de blocs deduplicats en lloc de LFS pla. Sense `HF_XET_HIGH_PERFORMANCE=1` (ja configurat en `vllm-coding`), la baixada pot anar per davall de 3MB/s encara que la xarxa i el `HF_TOKEN` vagen bé — amb esta variable activa la concorrència real (desenes de connexions TCP simultànies a CloudFront) i puja a >10MB/s. Sense token, a més, HuggingFace limita molt la taxa anònima: posa sempre `HF_TOKEN` encara que el model siga públic. Mentre baixa, `du -sh` sobre el volum de caché pot no reflectir el progrés real (reconstrueix en memòria abans d'escriure) — si dubtes que estiga penjat, comprova el trànsit de xarxa real (`cat /proc/net/dev` dins del contenidor) abans de reiniciar-lo.

**Crida amb eines ("tools"/function calling).** Cada servei vLLM que un client pot fer servir amb eines (OpenCode, o qualsevol crida amb `"tools"` en el `chat/completions`) necessita `--enable-auto-tool-choice` i `--tool-call-parser` propi del model — sense això, `tool_choice: "auto"` falla directament amb un error, o pitjor: el model raona que hauria de cridar l'eina (es veu en `reasoning_content`) però mai arriba a emetre un `tool_calls` real, i la resposta acaba en `finish_reason: "stop"` sense cap error visible (comprovat en directe amb `gpt-oss-20b`, 2026-09-09). El parser depèn de la família del model, no és intercanviable: `openai` per a tota la família gpt-oss (format "harmony"), `qwen3_xml` per a Qwen3 genèric (`vllm-cyberlab`), `qwen3_coder` per a la família Qwen3-Coder (`vllm-coding`, diferent del genèric `qwen3_xml`). Si afegixes un model nou, comprova `vllm serve --help=all | grep -A1 tool-call-parser` dins del contenidor per veure els parsers disponibles en la versió de vLLM instal·lada.

**Migrar una instància d'Open WebUI ja existent (no un desplegament nou).** Open WebUI guarda la configuració de connexions (`openai.*`, `ollama.*`, `rag.*`, entre altres) en la taula `config` de la seua base de dades la primera vegada que arranca, i des d'aleshores **ignora les variables d'entorn** del `compose.yaml` per a eixes claus concretes — només les aplica si encara no existeix cap valor guardat. Un contenidor que ja portava temps funcionant amb Ollama (com este desplegament abans de la migració) es queda amb `ollama.base_urls` apuntant a un host que ja no existeix, amb `openai.api_base_urls`/`openai.api_keys` pel connector "OpenAI" per defecte (`https://api.openai.com/v1`, clau buida) en lloc de LiteLLM, i amb `rag.embedding_engine=ollama` per als embeddings de la RAG (fitxers/coneixement pujats), també apuntant a Ollama. Es nota perquè el selector de models d'Open WebUI queda buit i la indexació de documents falla, encara que `docker compose up` s'haja executat correctament amb els envs nous.

La solució és corregir eixes files directament (una única vegada per instància migrada, no cada desplegament):

```bash
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" <<'EOSQL'
UPDATE config SET value = 'false'::json WHERE key = 'ollama.enable';
UPDATE config SET value = '[]'::json WHERE key = 'ollama.base_urls';
UPDATE config SET value = 'true'::json WHERE key = 'openai.enable';
UPDATE config SET value = '["http://litellm:4000/v1"]'::json WHERE key = 'openai.api_base_urls';
UPDATE config SET value = '["LA_CLAU_VIRTUAL_D_OPENWEBUI"]'::json WHERE key = 'openai.api_keys';
-- Mateix problema per als embeddings de la RAG (fitxers/coneixement pujats
-- a Open WebUI): es queden amb el motor "ollama" apuntant a un host mort.
UPDATE config SET value = '"openai"'::json WHERE key = 'rag.embedding_engine';
UPDATE config SET value = '"bge-m3"'::json WHERE key = 'rag.embedding_model';
UPDATE config SET value = '"http://litellm:4000/v1"'::json WHERE key = 'rag.openai.api_base_url';
UPDATE config SET value = '"LA_CLAU_VIRTUAL_D_OPENWEBUI"'::json WHERE key = 'rag.openai.api_key';
EOSQL
docker compose restart open-webui
```

Un desplegament **nou** (volum `dgx_openwebui_data`/base de dades buits) no pateix açò: aplica directament els valors de `compose.yaml` en el primer arrancada.

**⚠️ Torna a comprovar-ho després de CADA actualització d'Open WebUI.** Comprovat en actualitzar de v0.11.0 a v0.11.3 (2026-09-03): la migració va "re-sembrar" `rag.embedding_engine`, `rag.embedding_model`, `rag.openai.api_base_url` i `rag.openai.api_key` als valors de fàbrica (log: `Seeded 4 new config defaults`), esborrant la configuració de bge-m3/LiteLLM sense avís — no és exclusiu d'esta migració concreta, qualsevol versió futura pot re-sembrar claus de `config` de la mateixa manera. Després de qualsevol `docker compose up -d --build open-webui` amb `OPEN_WEBUI_VERSION` nova, executa (idempotent, no fa res si ja és correcte):

```bash
./scripts/openwebui-ensure-rag-config.sh
```

## Clients externs (OpenCode i altres eines OpenAI-compatibles)

Qualsevol eina que parle el protocol OpenAI (OpenCode, scripts, IDEs) s'ha de connectar a LiteLLM, mai a Open WebUI ni directament a un `vllm-*`. Crea-li una clau pròpia, restringida als models que necessita:

```bash
./scripts/litellm-create-key.sh el-teu-usuari 0 gpt-oss-120b,gpt-oss-20b,qwen3-coder-next
```

Configuració OpenAI-compatible genèrica:

```text
Base URL: https://api.spark-6169.cipfpbatoi.lan/v1
API key:  la clau virtual generada (sk-...)
```

**Per a OpenCode concretament**, [`opencode.example.jsonc`](opencode.example.jsonc) és una plantilla amb tots els models actuals (raonament, programació, i `batoi-model`/Qwen4 amb visió) i els límits de context/eixida ja correctes per a cadascun — copia-la a `~/.config/opencode/opencode.json`, segueix les instruccions del capçal (clau, fitxer de secret) i ja està. Cada model porta un prefix `[EN]`/`[DIS]` segons si el seu backend està arrancat ara (vegeu `litellm/config.yaml`); el "model" per defecte de la plantilla és sempre l'`[EN]` del moment — actualitza'l junt amb els prefixos si canvies quin backend tens actiu.

**Límits de context/eixida ("limit" en OpenCode).** Cada model té un `max-model-len` configurat en `compose.yaml`/`.env` (el límit real que accepta el servidor vLLM) i, per a OpenCode, un `limit.context`/`limit.output` corresponent en el seu `opencode.json` — si no coincidixen (per exemple, OpenCode assumint més context del que el servidor accepta), les peticions llargues fallen sense un error clar (comprovat en directe amb `qwen3-coder-next`, 2026-09-17: `VLLM_CODING_MAX_MODEL_LEN` estava a 32768 mentre el model suporta 262144 nativament, i OpenCode no tenia cap `limit` declarat). Si canvies el `MAX_MODEL_LEN` d'un model en `.env`, actualitza també el seu `limit.context` en `opencode.example.jsonc` (i en el teu `opencode.json` personal).

## Accés restringit per a grups (secretaria, alumnat, etc.)

Dos patrons diferents, segons si l'ús és per xat (persones) o per API (codi):

**Open WebUI (xat) amb documents privats d'un grup, p. ex. secretaria:**
1. Crear els comptes del grup a Admin Panel → Users → Add User (el signup està desactivat, `ENABLE_SIGNUP=false`).
2. Crear un Grup a Admin Panel → Groups i afegir-hi eixos comptes.
3. Crear la Knowledge Base a Workspace → Knowledge, pujar-hi documents (Tika + bge-m3 ja funcionen per a l'extracció/embeddings).
4. Posar l'accés de la Knowledge Base a eixe grup només, mai "public".

**Per a dades sensibles entre persones, este és el patró correcte — no el magatzem de vectors de LiteLLM** (vegeu més avall, "Privacitat entre magatzems": no aïlla per equip de veritat, qualsevol clau vàlida pot cercar-hi).

**API de LiteLLM directa (codi), p. ex. alumnat que vol cridar l'API ells mateixos:** clau virtual individual per persona, agrupades en un equip (team) amb límit compartit (`rpm_limit`/`tpm_limit`/pressupost agregats, no esgotar la GPU compartida), models restringits al que toca provar — vegeu `API_USUARIS.md`, secció "Grups grans amb límit compartit", i `scripts/litellm-create-team.sh`.

## Laboratori de ciberseguretat: model sense barreres de seguretat

**⚠️ NOMÉS per a un entorn molt controlat de proves (curs de ciberseguretat, red-team/pentest educatiu). Mai per a ús general.**

`vllm-cyberlab` serveix [`OBLITERATUS/Qwen3.8-27B-OBLITERATED`](https://huggingface.co/OBLITERATUS/Qwen3.8-27B-OBLITERATED) — un fine-tune "abliterated" (barreres de seguretat eliminades quirúrgicament) del `Qwen/Qwen3.8-27B` real d'Alibaba (publicat l'agost del 2026). El model card del propi autor (compte real i conegut de la comunitat de red-teaming, no un compte anònim/sospitós — verificat abans de desplegar-lo) ho diu clar: *"You are solely responsible for how you use this model and any content it generates"* i el desaconsella explícitament per a qui no tinga "technical understanding to use uncensored models responsibly".

Servei **opcional**, mai arranca amb `docker compose up -d` normal:

```bash
docker compose --profile cyberlab up -d --build vllm-cyberlab
```

Comparteix GPU amb `vllm-reasoning` (gpt-oss-120b): amb la memòria unificada d'esta DGX, **no engegues tots dos alhora** sense revisar `VLLM_REASONING_GPU_MEM_UTIL` + `VLLM_CYBERLAB_GPU_MEM_UTIL` (per defecte 0.65 cadascun — sumats, superen la memòria disponible).

**Accés restringit, no per defecte a tothom:**
- Clau LiteLLM pròpia i restringida (`./scripts/litellm-create-key.sh cyberlab-course 0 qwen3.8-cyber`), mai barrejada amb altres claus.
- A Open WebUI, el model ES VEU per a qualsevol usuari amb la clau de servei compartida (`OPENWEBUI_LITELLM_API_KEY`) en quant l'afiges als seus `models` (`/key/update`) — **cal restringir-lo després des de la UI** (Admin → Configuració → Models → `qwen3.8-cyber` → accés només al grup del curs de ciberseguretat) perquè no quede visible per a tot l'alumnat/professorat.
- A OpenCode, proveïdor `litellm-cyberlab` separat en `~/.config/opencode/opencode.json`, amb la seua pròpia clau — mai el proveïdor `litellm` general.

**Per aturar-lo** (allibera memòria, no esborra el model baixat):

```bash
docker stop dgx-vllm-cyberlab
```

## Magatzem de vectors de LiteLLM (pgvector)

LiteLLM pot exposar la seua pròpia Vector Store API OpenAI-compatible (`/v1/vector_stores/{id}/search`), perquè qualsevol client (OpenCode, scripts) puga fer RAG sense passar per Open WebUI. No és el mateix magatzem que la RAG interna d'Open WebUI (fitxers pujats des de la UI) — són dos usos diferents de la mateixa infraestructura pgvector.

**Arquitectura:** `litellm-pgvector` (connector no oficial de BerriAI, es construeix des del codi font fixat a un commit) reutilitza la base **`openwebui`** existent, però connectat amb un **rol propi** (`LITELLM_PGVECTOR_POSTGRES_USER`, creat per `postgres-init/03-create-litellm-pgvector-role.sh`) amb privilegis **només** sobre el seu **propi esquema Postgres** (`LITELLM_PGVECTOR_SCHEMA=litellm_pgvector`) — mai amb el rol `openwebui` ni sobre l'esquema `public`, on viuen les taules reals d'Open WebUI. Genera els embeddings cridant de nou a LiteLLM amb bge-m3, amb una clau virtual restringida a eixe model.

```text
client ──/v1/vector_stores/{id}/search──▶ litellm ──pg_vector──▶ litellm-pgvector ──openai/bge-m3──▶ litellm ──▶ vllm-embeddings
                                                                        │  (rol litellm_pgvector,
                                                                        │   NOMÉS accés a l'esquema
                                                                        │   litellm_pgvector)
                                                                        ▼
                                                    postgres:openwebui, esquema "litellm_pgvector"
                                                    (esquema "public" — taules reals d'Open WebUI —
                                                     estructuralment inaccessible per a este rol)
```

### ⚠️ Incident real de pèrdua de dades (2026-09-03) i com queda evitat

La primera versió d'este servei connectava amb el **rol `openwebui`** directament a l'esquema **`public`** (el mateix on viuen les taules reals d'Open WebUI) i executava `prisma db push --accept-data-loss` per crear les seues taules. `prisma db push` introspecciona **tot** l'esquema on es connecta i el reconcilia perquè coincidisca exactament amb el seu propi esquema Prisma (que només defineix `vector_stores`/`embeddings`) — **va esborrar totes les taules d'Open WebUI** (`chat`, `user`, `message`, `file`, `memory`..., producció real, xats i usuaris de veritat) sense cap avís més enllà del flag que ja vam passar nosaltres mateixos. Open WebUI es va poder recuperar tècnicament (Alembic recrea l'esquema sencer si no en troba cap), però totes les dades es van perdre igualment.

La solució definitiva no és una convenció ("aneu amb compte", "useu un esquema diferent") sinó un **límit de privilegis real**: el rol `litellm_pgvector` que fa servir el connector **no té cap privilegi sobre `public`** (`has_schema_privilege('litellm_pgvector','public','CREATE')` és `false`). Encara que `prisma db push` intentara tocar `public` — de fet ho va intentar en una prova amb un altre error de configuració mentre es corregia açò — Postgres li nega el permís (`permission denied for table ...`) abans que puga esborrar res. La convenció (esquema dedicat) i el límit de privilegis (GRANT restringit) es reforcen l'un a l'altre; només el segon és una garantia real.

**Problemes reals trobats i resolts, per si es torna a desplegar de zero:**

1. **`vector_store_registry` en `config.yaml` no funciona.** Issue oberta i coneguda de LiteLLM ([BerriAI/litellm#25947](https://github.com/BerriAI/litellm/issues/25947)) en la imatge `litellm-database:main-stable`: la secció es llig bé del YAML, però LiteLLM no l'aplica en arrancar (`vector_store_id is required..., got vector_store_id=None`, encara que hi estiga, dins de `litellm_params`). `litellm/config.yaml` no en declara cap i el registre es fa via l'API de gestió (`POST /vector_store/new`), que sí funciona i persisteix en la base de dades de LiteLLM.
2. **L'ID del magatzem el genera SEMPRE el connector** (UUID), no es pot triar un nom propi com `pgvector-bge-m3` per a fer-hi cerques — eixe nom només val com a etiqueta (`vector_store_name`) en el registre de LiteLLM. `scripts/litellm-register-vectorstore.sh` fa els dos passos (crear al connector, registrar l'UUID resultant a LiteLLM) automàticament.
3. **`EMBEDDING__MODEL` necessita el prefix `openai/`** (`openai/bge-m3`, no `bge-m3` a soles): el connector crida el SDK Python de LiteLLM directament (`litellm.aembedding(model=...)`), que necessita eixe prefix per a saber que ha de parlar el protocol OpenAI contra `EMBEDDING__BASE_URL` — sense ell falla amb `LLM Provider NOT provided`.
4. **`prisma generate` (client Python) baixa el motor a `$HOME/.cache/prisma-python/`**, no dins de `site-packages`: cal fixar `HOME` a un directori de l'usuari no-root *abans* de generar, o l'usuari no-root rep "Permission denied" en arrancar (la cau quedaria sota `/root`, il·legible).
5. **Crear un esquema nou requereix el privilegi `CREATE` a nivell de base de dades**, que expressament NO es concedeix al rol `litellm_pgvector` (mínim privilegi): l'esquema el crea sempre `postgres-init/03-create-litellm-pgvector-role.sh` (font única de veritat), no el propi contenidor en arrancar.
6. **El tipus `vector` (de l'extensió, creada en `public`) no és visible des d'un esquema aïllat.** `?schema=` en `DATABASE_URL` és imprescindible per a `prisma db push` (sense ell, Prisma assumeix `public` per defecte, com es va comprovar directament amb l'intent que l'incident de dalt va aturar), però **sobreescriu tot el `search_path` de la connexió**, deixant `public` fora. Per a `db push`, l'esquema Prisma es pedaça amb el tipus qualificat (`public.vector(1024)`). Per a l'**aplicació** (uvicorn), `containers/litellm-pgvector-entrypoint.py` fa servir una `DATABASE_URL` **diferent, sense `?schema=`**: Prisma obri un grup de connexions, i cadascuna torna a aplicar `?schema=` pel seu compte (sense `public`) — un pedaç de "just en connectar" (una sola connexió) fallava de forma intermitent segons quina connexió del grup atenguera la petició. Sense `?schema=`, cada connexió nova parteix del `search_path` per defecte que ja té fixat el **rol** (`postgres-init/03-...`, `litellm_pgvector, public`), que s'aplica sol a totes.
7. **La contrasenya de Postgres amb `/` o `+` trenca Prisma** (`invalid port number in database URL`), igual que amb `LITELLM_POSTGRES_PASSWORD` (vegeu més avall). La imatge codifica la contrasenya per URL en arrancar.
8. **`/v1/files` de LiteLLM no serveix per a pujar documents a este magatzem.** És una ruta genèrica per a proveïdors amb Files API nativa (OpenAI, Azure, Vertex, via `files_settings` en `config.yaml`) — el connector `pg_vector` no en té cap. Per indexar un fitxer sencer, `scripts/litellm-vectorstore-add-file.py` el trosseja, calcula els embeddings amb bge-m3 i els insereix per lots directament al connector (vegeu "Ús" més avall).

**Ús** (amb una clau virtual de LiteLLM, mai la mestra):

```bash
curl https://api.spark-6169.cipfpbatoi.lan/v1/vector_stores/EL_UUID/search \
  -H 'Authorization: Bearer sk-CANVIA_ACI' \
  -H 'Content-Type: application/json' \
  -d '{"query": "text a cercar"}'
```

**Indexar un fitxer de text sencer** (el trosseja per paràgrafs, calcula els embeddings amb bge-m3 i els insereix per lots):

```bash
LITELLM_API_KEY=sk-CANVIA_ACI ./scripts/litellm-vectorstore-add-file.py document.txt EL_UUID
```

Inserir un tros solt requereix l'embedding ja calculat (el connector no accepta text pla per a inserir, només per a cercar) — via LiteLLM i després el connector directament (loopback, `LITELLM_PGVECTOR_PORT`):

```bash
VEC=$(curl -s https://api.spark-6169.cipfpbatoi.lan/v1/embeddings \
  -H 'Authorization: Bearer sk-CANVIA_ACI' -H 'Content-Type: application/json' \
  -d '{"model":"bge-m3","input":"text a indexar"}' \
  | python3 -c "import json,sys; print(json.dumps(json.load(sys.stdin)['data'][0]['embedding']))")
curl "http://127.0.0.1:${LITELLM_PGVECTOR_PORT:-8010}/v1/vector_stores/EL_UUID/embeddings" \
  -H "Authorization: Bearer ${LITELLM_PGVECTOR_SERVER_API_KEY}" -H 'Content-Type: application/json' \
  -d "{\"content\":\"text a indexar\",\"embedding\":${VEC}}"
```

**Privacitat entre magatzems (comprovat 2026-09-03): només és separació lògica, no forçada.** Un magatzem propi per equip (`./scripts/litellm-register-vectorstore.sh nom-equip`) separa el contingut, però **qualsevol clau vàlida de LiteLLM pot cercar en qualsevol magatzem**: registrar-lo (`POST /vector_store/new`) només ho pot fer l'admin, i el `team_id` del magatzem sempre acaba buit — per codi, un magatzem sense `team_id` és accessible per a totes les claus, sense excepció. Per a documents que necessiten control d'accés real entre persones (per exemple, informació sensible d'alumnat), usa el sistema de Grups + Knowledge d'Open WebUI (accés per usuari autenticat), no els magatzems de vectors de LiteLLM.

## Cerca web (SearXNG)

Hi ha un servei `searxng` (cercador meta privat) **només per a ús intern** — cap port publicat, només accessible des de la xarxa Docker (`open-webui` i `litellm`). Dos camins d'ús:

- **Open WebUI**: cerca web nativa, activable per usuari en un xat. Configurat via `ENABLE_WEB_SEARCH`, `WEB_SEARCH_ENGINE=searxng` i `SEARXNG_QUERY_URL` en `compose.yaml`.
- **LiteLLM**: `search_tools` en `litellm/config.yaml` exposa `POST /v1/search/searxng-search` a qualsevol client amb clau virtual (OpenCode, scripts), igual que amb els vLLM — mai la clau mestra:

  ```bash
  curl http://127.0.0.1:4000/v1/search/searxng-search \
    -H "Authorization: Bearer sk-..." -H 'Content-Type: application/json' \
    -d '{"query": "el que vulgues cercar"}'
  ```

**⚠️ Mateix problema que Open WebUI/Ollama (vegeu més amunt): en una instància ja existent, les claus `web.search.*` poden quedar ja presents a la base de dades (encara que buides/`false`) des d'abans d'activar açò, i Open WebUI ignora llavors les variables d'entorn.** Comprovat 2026-12-16: calia forçar-ho amb SQL (una única vegada, no cada desplegament):

```bash
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" <<'EOSQL'
UPDATE config SET value = 'true'::json WHERE key = 'web.search.enable';
UPDATE config SET value = '"searxng"'::json WHERE key = 'web.search.engine';
UPDATE config SET value = '"http://searxng:8080/search?q=<query>"'::json WHERE key = 'web.search.searxng_query_url';
EOSQL
docker compose restart open-webui
```

Un desplegament **nou** (base de dades buida) no pateix açò.

**Limiter desactivat.** `searxng/settings.yml` posa `server.limiter: false` perquè este desplegament no té Redis i el limiter (anti-bot, pensat per a trànsit anònim d'una instància pública) no té sentit quan els únics clients són `open-webui` i `litellm` des de la xarxa interna. Si mai es publica `searxng` cap a fora, cal reconsiderar-ho (Redis + `limiter: true`).

**Motors de cerca.** Alguns motors per defecte no arranquen sense `general.contact_url` (`wikipedia`, `wikidata`, `openstreetmap` — no és crític, en queden d'altres) i DuckDuckGo pot respondre amb CAPTCHA segons el moment (motor "no responsiu" puntual, no un error del desplegament). Verificat en directe amb Google CSE: resultats reals.

## Desplegament

### 1. Preparar `.env`

```bash
cp .env.example .env
SECRET="$(openssl rand -base64 48 | tr -d '\n')"
sed -i "0,/CANVIA_AQUEST_SECRET/s//${SECRET}/" .env
nano .env
chmod 600 .env
```

Cal generar/canviar, com a mínim:

```dotenv
WEBUI_URL=https://spark-6169.cipfpbatoi.lan
LITELLM_URL=https://api.spark-6169.cipfpbatoi.lan
WEBUI_ADMIN_EMAIL=correu-administrador
WEBUI_ADMIN_PASSWORD=contrasenya-llarga-i-unica
POSTGRES_PASSWORD=...              # openssl rand -hex 24
LITELLM_POSTGRES_PASSWORD=...      # openssl rand -hex 24
LITELLM_MASTER_KEY=...             # echo "sk-$(openssl rand -hex 32)"
LITELLM_SALT_KEY=...               # openssl rand -base64 48
VLLM_EMBEDDINGS_API_KEY=...        # echo "sk-$(openssl rand -hex 32)"
VLLM_REASONING_LITE_API_KEY=...    # echo "sk-$(openssl rand -hex 32)", gpt-oss-20b (actiu per defecte)
VLLM_REASONING_API_KEY=...         # echo "sk-$(openssl rand -hex 32)", gpt-oss-120b (opcional, parat per defecte)
VLLM_CODING_API_KEY=...            # echo "sk-$(openssl rand -hex 32)", només si actives el perfil coding
VLLM_CODING_MODEL=...              # confirma el model, vegeu secció anterior
LITELLM_PGVECTOR_SERVER_API_KEY=...  # echo "sk-$(openssl rand -hex 32)", només si vols el magatzem de vectors
```

`OPENWEBUI_LITELLM_API_KEY` (pas 4) i `LITELLM_PGVECTOR_EMBEDDING_API_KEY` (pas 6) es generen més avant: deixa els placeholders de moment.

### 2. Validar la DGX

```bash
./scripts/preflight.sh
```

### 3. Alçar la base, els vLLM i LiteLLM (encara sense Open WebUI)

```bash
docker compose up -d --build postgres vllm-embeddings vllm-reasoning-lite litellm
docker compose ps
```

Espera que `vllm-reasoning-lite` estiga `healthy` (model de ~22GB; sense `HF_TOKEN` la baixada anònima de HuggingFace pot anar lenta —comprova `blobs/*.incomplete` dins del volum abans de donar-ho per penjat, no és el bloqueig de compilació de `bge-m3`). Si en lloc del model per defecte vols també `gpt-oss-120b`, descomenta el seu bloc en `litellm/config.yaml` i afig `vllm-reasoning` a l'ordre anterior — però no l'engegues junt amb `vllm-cyberlab` (vegeu "Memòria unificada compartida" més amunt).

### 4. Generar la clau d'Open WebUI en LiteLLM

```bash
./scripts/litellm-create-key.sh openwebui-service 0 bge-m3,gpt-oss-20b
```

Copia el `key` de la resposta a `OPENWEBUI_LITELLM_API_KEY` en `.env`.

### 5. Alçar Open WebUI i Caddy

```bash
docker compose up -d --build
```

Per a proves locals amb Tika i cada vLLM accessibles des de localhost:

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d
```

### 6. Magatzem de vectors de LiteLLM (opcional)

```bash
docker compose up -d --build litellm-pgvector
./scripts/litellm-create-key.sh litellm-pgvector-service 0 bge-m3
```

Copia el `key` de la resposta a `LITELLM_PGVECTOR_EMBEDDING_API_KEY` en `.env`, aplica-ho i registra el magatzem:

```bash
docker compose up -d litellm-pgvector
./scripts/litellm-register-vectorstore.sh
```

Anota el `vector_store_id` (UUID) que imprimeix: cal per a `/v1/vector_stores/{id}/search`. Detalls en la secció següent.

### 7. Activar el model de programació (opcional)

```bash
docker compose --profile coding up -d --build vllm-coding
```

Després, descomenta el bloc `qwen3-coder-next` en `litellm/config.yaml` i:

```bash
docker compose up -d litellm
```

### 8. Comprovar

```bash
./scripts/smoke-test.sh
curl http://127.0.0.1:4000/health/liveliness
curl http://127.0.0.1:3000/health
./scripts/openwebui-ensure-rag-config.sh
```

## Gestió d'usuaris i claus (LiteLLM)

Tota la gestió de claus es fa contra LiteLLM, en loopback, amb la clau mestra — mai amb la clau mestra des d'un client final:

```bash
./scripts/litellm-create-key.sh professorat-maria 20 gpt-oss-20b,bge-m3
./scripts/litellm-create-key.sh alumnat-grup1a 5 gpt-oss-20b
./scripts/litellm-create-key.sh integracio-moodle 0
```

- El 2n paràmetre és el pressupost en USD (0 = sense límit; útil encara sense facturació real, LiteLLM comptabilitza l'ús igualment).
- El 3r paràmetre restringeix els models visibles per a eixa clau; buit = tots els de `model_list`.
- La UI d'administració (usuaris, claus, despesa per clau) és `https://api.spark-6169.cipfpbatoi.lan/ui`, autenticada amb `LITELLM_MASTER_KEY`.

Detalls i exemples de crida a l'API queden en [API_USUARIS.md](API_USUARIS.md).

## PostgreSQL + pgvector

El contenidor `postgres` no publica cap port: només és accessible des de la xarxa Docker `dgx_ai_backend`. Allotja dues bases amb rols separats:

- `openwebui` (rol `openwebui`): usuaris, xats i, mitjançant `VECTOR_DB=pgvector`, els embeddings de la RAG d'Open WebUI.
- `litellm` (rol `litellm`): claus virtuals, usuaris, pressupostos i logs d'ús de LiteLLM.

`postgres-init/01-enable-vector.sql` crea l'extensió `vector`; `postgres-init/02-create-litellm-db.sh` crea el rol i la base de LiteLLM. Tots dos només s'executen quan el volum `dgx_postgres_data` és nou.

## Apache Tika

Sense canvis respecte al backend d'inferència: Open WebUI hi continua accedint via `http://tika:9998` per a extracció de contingut (PDF, DOCX, ODT...). No publica cap port en producció.

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d tika
curl http://127.0.0.1:9998/version
```

## Còpies

```bash
make backup
```

Còpia només `dgx_openwebui_data` i `dgx_postgres_data` (usuaris, xats, vectors, claus i pressupostos de LiteLLM): és l'única dada irrecuperable. Les caches de vLLM (`dgx_vllm_*_cache`) es regeneren descarregant de nou des de Hugging Face i no es copien.

Restauració:

```bash
./scripts/restore.sh backups/AAAAMMDD-HHMMSS
```

## Proves

```bash
make test-vllm SERVICE=reasoning-lite  # requereix compose.dev.yaml
make test-litellm API_KEY=sk-... MODEL=gpt-oss-20b
LITELLM_API_BASE_URL=https://api.spark-6169.cipfpbatoi.lan \
LITELLM_API_KEY=sk-... \
./scripts/test-litellm-api.sh gpt-oss-20b
```

## GitHub

```bash
git init
git add .
git commit -m "feat: substitueix Ollama per vLLM+LiteLLM com a backend d'inferència"
git branch -M main
git remote add origin git@github.com:ORGANITZACIO/dgx-spark-ai.git
git push -u origin main
```

El repositori ha de ser privat. `.env`, còpies i secrets no s'han de pujar.

## Notes de seguretat

- Cap servei d'inferència (vLLM) ni la base de dades es publica fora de la xarxa Docker; només Open WebUI i LiteLLM tenen loopback per a administració local.
- `LITELLM_MASTER_KEY` dona accés total (crear/revocar claus, `/ui`, veure despesa de tothom): no s'usa mai en Open WebUI, scripts d'usuari final ni automatitzacions — sols en `scripts/litellm-create-key.sh`, en loopback.
- `litellm/config.yaml` té `general_settings.disable_env_credential_login: true`: tanca l'entrada a `/ui` amb la clau mestra (o `UI_USERNAME`/`UI_PASSWORD`, no usades ací) com a contrasenya compartida d'admin. Cal almenys un usuari `proxy_admin` propi amb contrasenya (Internal Users → Invite User a `/ui`) **abans** d'activar-ho, o et quedes fora de la UI. Si cal recuperar l'accés d'emergència, posa-ho temporalment a `false`, entra amb la clau mestra i torna a activar-ho després de crear/recuperar un usuari.
- Cada usuari o aplicació ha de tindre una clau virtual pròpia amb els models i el pressupost mínims necessaris.
- `LITELLM_SALT_KEY` s'ha de fixar i conservar: xifra les claus de proveïdor guardades en PostgreSQL; perdre-la trenca el desxifratge d'eixes dades.
- Les claus internes `VLLM_*_API_KEY` viatgen només per la xarxa Docker, però mai han d'estar buides (defensa en profunditat).
- `litellm` encara no porta `read_only`/`user:` propi com la resta de contenidors (gap conegut, no una excepció silenciosa): abans de confiar-hi en producció, valida que arranca bé amb eixe enduriment afegit i aplica'l.
- Encara falten quotes estrictes per usuari més enllà del pressupost de LiteLLM. Per a alumnat a escala, revisa `max_budget` i `rpm`/`tpm` per clau.
- **LiteLLM i Open WebUI han tingut CVE crítics reals** (escalada de privilegis a admin, lectura de fitxers sense autenticar que filtra `LITELLM_MASTER_KEY`, XSS emmagatzemat, SSRF...). `LITELLM_VERSION` és la tag flotant `main-stable` (no una versió fixa): `docker compose pull litellm && docker compose up -d litellm` l'actualitza al build estable més recent. `OPEN_WEBUI_VERSION` sí està fixada en `.env`/`.env.example`: cal pujar-la i `docker compose build --pull open-webui && docker compose up -d open-webui`, i després **repetir sempre `make openwebui-ensure-rag-config`** (vegeu l'avís de dalt sobre migracions que re-sembren la configuració de RAG). Comprova periòdicament (p. ex. `https://github.com/BerriAI/litellm/security/advisories` i `https://github.com/open-webui/open-webui/releases`) si cal actualitzar. Bump del 2026-12-17: `OPEN_WEBUI_VERSION` v0.12.4→v0.14.0 (totes dues amb avís de "security fixes" sense CVE detallat). Porta migracions d'esquema (Alembic) de les versions intermèdies v0.13.0 i v0.13.5 — `make backup` abans, i mai actualitzacions "rolling" amb múltiples workers/instàncies a la vegada. Verificat en este desplegament: `make openwebui-ensure-rag-config` i les claus `web.search.*` (cerca SearXNG) van sobreviure la migració sense re-sembrar-se, però comprova-ho igualment després de qualsevol bump futur.
- **vLLM, Caddy i Tika també tenen CVE amb avisos de seguretat (GitHub Security Advisories, no CVE-feeds genèrics, que van plens de falsos positius i entrades duplicades/contradictòries).** Comprova-ho en `https://github.com/vllm-project/vllm/security/advisories`, `https://github.com/caddyserver/caddy/security/advisories` i `https://nvd.nist.gov/vuln/search?query=apache+tika` abans de donar per bo que una versió fixada continua sent segura. Bump del 2026-11-19: `VLLM_VERSION` v0.29.0→v0.34.0 (GHSA-q9v9-qpjp-fc24, crash de l'`EngineCore` sense autenticar via prompt fora de rang, explotable per qualsevol usuari de LiteLLM; GHSA-5r3c-5x4v-8gjh, DoS per pressupost de media), `caddy` 2.11.4→2.11.9 (GHSA-r766-rf9f-588h, bypass de Host/`:authority` amb segments de punt), `TIKA_VERSION` 3.1.0.0-full→3.3.3.0-full (CVE-2026-66755, lectura arbitrària de fitxers via ISA-Tab). Verifica sempre `docker manifest inspect <imatge>:<etiqueta>` abans de fixar una versió nova (build `linux/arm64` real, no només `amd64`).

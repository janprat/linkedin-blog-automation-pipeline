# Fase 2: creatius per a LinkedIn (passos nous)

Fitxer: `n8n_blog_agent.json` (versió amb creatius, 31 nodes).

## Què s'hi afegeix

Per a cadascun dels 2 articles de la setmana:

1. **Claude Sonnet 5.5** escriu el post de LinkedIn:
   - una versió en català i una en castellà (80-150 paraules, primera línia en negreta Unicode, amb el marcador [ENLLAÇ A L'ARTICLE]);
   - 3-5 hashtags;
   - el text alternatiu de la imatge;
   - el prompt de la imatge.
2. **Nano Banana 2** (`gemini-3.1-flash-image`) genera una imatge quadrada (1:1) amb una infografia i text en castellà, amb l'estil que defineixis a la configuració. La cantonada de dalt a la dreta queda buida per afegir-hi el logo a mà.
3. La imatge es desa en una carpeta de **Google Drive**.
4. Els textos i l'enllaç a la imatge es desen a la pestanya nova **`creatius`**.
5. El correu al revisor inclou, sota cada article, el post de LinkedIn i la imatge adjunta.

També s'ha canviat un model: **el rànquing de temes es fa amb Sonnet 5.5** (fixat al node *Prepara context*). La redacció dels articles continua amb `MODEL` (Opus 5.5).

## Passos

### 1. Clau de Gemini
1. Ves a **aistudio.google.com** → *Get API key* → *Create API key*.
2. Activa la facturació al projecte de Google Cloud associat. Sense facturació, el model d'imatges pot retornar errors de quota.

### 2. Credencial nova a n8n
**Credentials → Add credential → Header Auth**:
- **Nom de la credencial:** `Gemini API (Nano Banana)`. Posa-li un nom propi perquè no es barregi amb altres credencials Header Auth.
- **Name:** `x-goog-api-key`
- **Value:** la clau de Gemini

### 3. Carpeta de Drive
Crea una carpeta, per exemple "[EMPRESA] · Imatges blog". Copia'n l'ID: és la part final de l'URL, després de `/folders/`.

### 4. Pestanya nova al Google Sheet
Afegeix la pestanya **`creatius`** i importa-hi `full_creatius.csv` (només capçaleres).

### 5. Importa el workflow nou
1. Importa `n8n_blog_agent.json`.
2. Torna a omplir el node **Configuració**. Hi ha camps nous:
   - `DRIVE_FOLDER_ID`: l'ID de la carpeta de Drive.
   - `GEMINI_IMAGE_MODEL`: deixa `gemini-3.1-flash-image`.
   - `MODEL_XARXES`: deixa `claude-sonnet-5-5`.
   - `ESTIL_IMATGE`: l'estil visual de les imatges. Ajusta'l als colors de [EMPRESA]. Aquest text s'afegeix a cada prompt.
3. Assigna les credencials:
   - **Nano Banana: genera imatge** → `Gemini API (Nano Banana)`
   - **Claude: post de LinkedIn** → la teva credencial d'Anthropic
   - **Puja imatge a Drive** → Google Drive OAuth2 (la crea n8n en iniciar sessió amb Google)
   - **Desa creatius** → Google Sheets
   - La resta, com abans.

### 6. Prova
Executa el workflow des del node **Cada dilluns 8:00**. Després comprova:
- la pestanya `creatius`;
- que la carpeta de Drive tingui 2 imatges;
- que el correu del revisor porti 2 imatges adjuntes.

## Notes
- **Si la imatge falla** (quota, filtre de seguretat): el workflow continua igualment. El correu indica que no hi ha imatge i el full `creatius` posa "sense imatge". El detall de l'error és a la sortida del node *Extreu imatge*.
- **Format:** la imatge és quadrada (1:1), que funciona bé al feed de LinkedIn. Si la vols horitzontal, canvia "Square 1:1 format" per "Landscape 1.91:1 format" al node *Parseja creatius*.
- **Model d'imatge:** Google també té *Nano Banana 2.1* (`gemini-nano-banana-2.1`), però a la documentació només surt per a la seva API nova (Interactions). El workflow fa servir l'API `generateContent`, que està documentada amb `gemini-3.1-flash-image`.
- **Marca d'aigua:** totes les imatges porten la marca d'aigua invisible SynthID de Google.


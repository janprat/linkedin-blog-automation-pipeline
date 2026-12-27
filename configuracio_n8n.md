# Configurar l'agent del blog de [EMPRESA] a n8n

Fitxer del workflow: `n8n_blog_agent.json` (31 nodes). Aquesta guia cobreix els articles; els posts i les imatges són a `configuracio_creatius.md`.

## Què fa

**Cada dilluns a les 8:00 (hora de Madrid):**

1. Llegeix la memòria (Google Doc), els articles ja publicats i els temes que l'equip ha proposat (Google Sheet).
2. Llegeix 4 feeds RSS (Power Platform, Microsoft 365, .NET, Xataka). Si un feed falla, el workflow continua.
3. Claude busca a la web les notícies de la setmana i fa una llista d'entre 8 i 15 temes candidats. Hi entren tots els temes proposats per l'equip, els que surten de les notícies i temes de servei que cobreixen els buits del blog. Puntua cada candidat de 0 a 10 en cinc criteris.
4. El workflow calcula la nota final amb aquests pesos i ordena tots els temes:

   | Criteri | Pes |
   |---|---|
   | Rellevància per als serveis de [EMPRESA] | 30% |
   | Actualitat | 25% |
   | Buit al blog (poc cobert fins ara) | 20% |
   | Prioritat de negoci (Veri*Factu i buits) | 15% |
   | Interès per al públic | 10% |

   Els pesos es canvien al principi del node **Puntua i ordena els temes**.
5. Desa el rànquing complet al full `ranking`, amb les notes i la justificació de cada tema.
6. Claude redacta els **2 temes millor puntuats**, cadascun en català i en castellà, amb títol, slug, meta descripció, categoria, etiquetes i fonts.
7. Desa els esborranys al full `esborranys` i els afegeix al full `articles` com a "pendent de publicar", perquè no es tornin a proposar.
8. Envia un correu al revisor amb els dos articles.
9. Si s'ha fet servir un tema proposat per l'equip, el marca com a `fet`.

**En qualsevol moment:** el node **Formulari: proposa un tema** crea un formulari web. Cada tema que s'hi envia es desa com a `pendent` i entra al rànquing del dilluns següent.

## Passos de configuració

Abans de començar, substitueix `[EMPRESA]`, `[DOMINI]` i `https://www.example.com/contacte/` pels teus valors al JSON i a `memoria_marca.md`.

### 1. Google Sheet
Crea un Google Sheet amb aquestes 4 pestanyes (els noms han de coincidir exactament):

| Pestanya | Contingut inicial |
|---|---|
| `articles` | Importa `articles.csv` (substitueix la fila d'exemple) |
| `temes_proposats` | Importa `full_temes_proposats.csv` (només capçaleres) |
| `esborranys` | Importa `full_esborranys.csv` (només capçaleres) |
| `ranking` | Importa `full_ranking.csv` (només capçaleres) |

Copia l'ID del full: és la part de l'URL que hi ha entre `/d/` i `/edit`.

### 2. Google Doc de la memòria
Crea un Google Doc amb el contingut de `memoria_marca.md` (o exporta el document de memòria a Google Docs) i copia'n l'ID.

### 3. Importa el workflow
A n8n: **Workflows → Import from File** i tria `n8n_blog_agent.json`.

### 4. Node "Configuració"
Omple aquests camps:
- `SHEET_ID`: l'ID del Google Sheet.
- `MEMORIA_DOC_ID`: l'ID del Google Doc.
- `EMAIL_REVISOR`: el correu del revisor.
- `MODEL`: deixa `claude-opus-5-5`.

Al node **Guarda tema proposat** (la branca del formulari), posa també l'ID del Google Sheet.

### 5. Credencials
| Credencial | Nodes | Com |
|---|---|---|
| **Anthropic API** (tipus *Header Auth*) | Els 2 nodes "Claude: ..." | Name: `x-api-key` · Value: la teva API key de console.anthropic.com |
| **Google Sheets OAuth2** | Tots els nodes de Google Sheets | Inicia sessió amb el compte de Google propietari del full |
| **Google Docs OAuth2** | Llegeix memòria | El mateix compte |
| **Gmail OAuth2** | Envia al revisor | El compte des del qual s'enviarà el correu |

### 6. Prova i activa
1. Obre el node **Cada dilluns 8:00** i prem **Execute workflow**. Tarda uns quants minuts, perquè Claude busca a la web i redacta 2 articles en 2 idiomes.
2. Revisa els fulls `ranking` i `esborranys` i el correu.
3. Activa el workflow amb l'interruptor **Active**.
4. Comparteix l'URL de producció del formulari (node del formulari → *Production URL*) amb qui hagi de proposar temes.

## Notes
- **Fallbacks:** les crides porten `fallbacks: "default"`. Si el model principal declina una petició, l'API la torna a provar amb un model alternatiu.
- **Errors:** si Claude no retorna un JSON vàlid o la resposta es talla, el workflow s'atura amb un missatge clar. Només cal tornar-lo a executar.
- **Quan es publica un article:** omple `data_publicacio` i `url` a la fila corresponent del full `articles`.
- **Actualitzar la memòria:** qualsevol canvi al Google Doc (to, serveis prioritaris, temes a evitar) s'aplica a la següent execució.

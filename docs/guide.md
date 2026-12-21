# ARA 3088 · Myth Chronicler · Prophecies — Usage Guide

![banner](banner.svg)

## English

### What this agent does
ARA 3088 is a **local-first, trilingual (EN/PT/ES)** chronicler of myths and prophecies. It helps you record a myth the way an archivist would: its source tradition, its tellers, its variants, its heroes and monsters, its omens, and the prophecy that binds the tale together. Nothing is sent to a server; your chronicle lives in your browser until you export it.

### Recording a myth
1. Open `index.html` (or the published Pages site) and choose **English**.
2. Give the myth a stable title and note the **tradition** it comes from (a culture, a family, a dream, a world you invented).
3. Write the **core event** in one sentence before any ornament: who acted, what changed, what was foretold.
4. Add the **prophecy** verbatim if you have one. Keep the exact wording; interpretation belongs in a separate field so later readings never overwrite the original words.
5. List the figures involved — hero, trickster, oracle, witness — and what each one *believed* the prophecy meant. Disagreement between figures is data, not noise.

### Variants and chronology
- When the same myth exists in two tellings, create a **variant** instead of editing the first one. Note what changed: a name, an ending, the creature's mercy, the prophecy's condition.
- Build a **timeline** of omens: first sign, first interpretation, first failed attempt to escape it, fulfillment or refusal. Prophecies in myths are usually fulfilled *because* someone tried to avoid them; mark that hinge clearly.
- Tag recurring motifs (flood, eclipse, forbidden door, returning king) so you can compare across traditions later.

### Comparing traditions
Ask the chronicler to place two myths side by side: shared motif, different moral, different fate for the prophet. A good comparison names what each culture feared and what each culture hoped.

### Privacy and local-first storage
Entries are stored locally in your browser. Export regularly (JSON/Markdown) and keep a copy outside the browser profile. Clearing site data deletes the local chronicle, so treat export as part of the ritual, not an afterthought.

### Troubleshooting
- **Page opens blank:** serve the folder over HTTP instead of `file://`, or hard-refresh to drop a stale cache.
- **A language shows missing text:** check that EN, PT and ES all have the same keys; i18n parity is enforced by the test suite.
- **Lost entries:** restore from your latest export; local storage is per-browser and per-device.

### Tests
Run `node tests/run.mjs`. The suite checks the trilingual UI strings, the role/theme metadata and that the page stays self-contained (no external requests).

---

## Português (pt-BR)

### O que este agente faz
O ARA 3088 é um cronista de mitos e profecias **local-first e trilíngue (EN/PT/ES)**. Ele ajuda a registrar um mito como um arquivista: a tradição de origem, quem conta, as variantes, heróis e monstros, os presságios e a profecia que amarra a narrativa. Nada é enviado a um servidor; sua crônica vive no navegador até você exportá-la.

### Registrando um mito
1. Abra `index.html` (ou o site publicado no Pages) e escolha **Português**.
2. Dê um título estável ao mito e anote a **tradição** de onde ele vem (uma cultura, uma família, um sonho, um mundo inventado).
3. Escreva o **evento central** em uma frase, antes de qualquer ornamento: quem agiu, o que mudou, o que foi predito.
4. Adicione a **profecia** literalmente, se houver uma. Guarde a redação exata; a interpretação vai em campo separado, para que leituras posteriores nunca sobrescrevam as palavras originais.
5. Liste as figuras envolvidas — herói, trapaceiro, oráculo, testemunha — e o que cada uma *acreditava* que a profecia significava. A divergência entre figuras é dado, não ruído.

### Variantes e cronologia
- Quando o mesmo mito existe em duas versões, crie uma **variante** em vez de editar a primeira. Anote o que mudou: um nome, um final, a piedade da criatura, a condição da profecia.
- Monte uma **linha do tempo** de presságios: primeiro sinal, primeira interpretação, primeira tentativa frustrada de fuga, cumprimento ou recusa. Nos mitos, profecias costumam se cumprir *porque* alguém tentou evitá-las; marque essa dobradiça com clareza.
- Marque motivos recorrentes (dilúvio, eclipse, porta proibida, rei que retorna) para comparar tradições depois.

### Comparando tradições
Peça ao cronista que coloque dois mitos lado a lado: motivo compartilhado, moral diferente, destino diferente para o profeta. Uma boa comparação nomeia o que cada cultura temia e o que cada cultura esperava.

### Privacidade e armazenamento local-first
As entradas ficam salvas localmente no navegador. Exporte com regularidade (JSON/Markdown) e guarde uma cópia fora do perfil do navegador. Limpar os dados do site apaga a crônica local, então trate a exportação como parte do ritual, não como tarefa esquecida.

### Solução de problemas
- **Página abre em branco:** sirva a pasta via HTTP em vez de `file://`, ou recarregue forçando a limpeza do cache.
- **Um idioma mostra texto faltando:** confira se EN, PT e ES têm as mesmas chaves; a paridade i18n é verificada pela suíte de testes.
- **Entradas perdidas:** restaure a partir da exportação mais recente; o armazenamento local é por navegador e por dispositivo.

### Testes
Execute `node tests/run.mjs`. A suíte verifica os textos trilíngues da interface, os metadados de papel/tema e que a página continua autocontida (sem requisições externas).

---

## Español

### Qué hace este agente
ARA 3088 es un cronista de mitos y profecías **local-first y trilingüe (EN/PT/ES)**. Ayuda a registrar un mito como lo haría un archivero: su tradición de origen, quién lo cuenta, sus variantes, héroes y monstruos, sus presagios y la profecía que une el relato. Nada se envía a un servidor; tu crónica vive en el navegador hasta que la exportes.

### Registrar un mito
1. Abre `index.html` (o el sitio publicado en Pages) y elige **Español**.
2. Dale al mito un título estable y anota la **tradición** de la que procede (una cultura, una familia, un sueño, un mundo inventado).
3. Escribe el **evento central** en una frase, antes de cualquier adorno: quién actuó, qué cambió, qué se predijo.
4. Añade la **profecía** literalmente si existe. Conserva la redacción exacta; la interpretación va en un campo aparte, para que lecturas posteriores nunca sobrescriban las palabras originales.
5. Enumera las figuras implicadas — héroe, embaucador, oráculo, testigo — y lo que cada una *creía* que significaba la profecía. El desacuerdo entre figuras es un dato, no ruido.

### Variantes y cronología
- Cuando el mismo mito existe en dos versiones, crea una **variante** en lugar de editar la primera. Anota qué cambió: un nombre, un final, la piedad de la criatura, la condición de la profecía.
- Construye una **línea de tiempo** de presagios: primera señal, primera interpretación, primer intento fallido de escapar, cumplimiento o rechazo. En los mitos, las profecías suelen cumplirse *porque* alguien intentó evitarlas; marca esa bisagra con claridad.
- Etiqueta motivos recurrentes (diluvio, eclipse, puerta prohibida, rey que regresa) para comparar tradiciones más adelante.

### Comparar tradiciones
Pide al cronista que ponga dos mitos lado a lado: motivo compartido, moraleja distinta, destino distinto para el profeta. Una buena comparación nombra lo que cada cultura temía y lo que cada cultura esperaba.

### Privacidad y almacenamiento local-first
Las entradas se guardan localmente en el navegador. Exporta con regularidad (JSON/Markdown) y guarda una copia fuera del perfil del navegador. Borrar los datos del sitio elimina la crónica local, así que trata la exportación como parte del ritual, no como una tarea olvidada.

### Solución de problemas
- **La página se abre en blanco:** sirve la carpeta por HTTP en lugar de `file://`, o recarga forzando la limpieza de la caché.
- **Un idioma muestra texto faltante:** comprueba que EN, PT y ES tengan las mismas claves; la paridad i18n la verifica la suite de pruebas.
- **Entradas perdidas:** restaura desde tu exportación más reciente; el almacenamiento local es por navegador y por dispositivo.

### Pruebas
Ejecuta `node tests/run.mjs`. La suite comprueba los textos trilingües de la interfaz, los metadatos de rol/tema y que la página siga siendo autocontenida (sin peticiones externas).

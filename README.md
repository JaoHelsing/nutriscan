# NutriScan — Distribuição

Repositório **público** de distribuição do NutriScan. Serve só para:

1. **`version.json`** — manifesto que o app lê para saber se há atualização. O app
   busca este arquivo em
   `https://raw.githubusercontent.com/jpcalabrezmoura/nutriscan/main/version.json`.
2. **Releases** — cada versão publica o instalador `NutriScan-Setup-x.y.z.exe` como
   asset de uma Release com tag `vx.y.z`.

> O código-fonte do NutriScan **não** fica aqui (este repo é só distribuição/updates).

## Publicar uma nova versão

1. Gere o instalador (`python build.py` no repo de desenvolvimento).
2. Crie uma Release com a tag `vx.y.z` e anexe o `NutriScan-Setup-x.y.z.exe`.
3. Atualize o `version.json` na branch `main`:

```json
{
  "versao": "x.y.z",
  "minima": "x.y.z",
  "url": "https://github.com/jpcalabrezmoura/nutriscan/releases/download/vx.y.z/NutriScan-Setup-x.y.z.exe",
  "notas": "O que mudou."
}
```

- `versao`: versão mais nova.
- `minima`: menor versão ainda permitida (abaixo dela o update vira obrigatório).
- `url`: **sempre** preencher — link direto do `.exe` da Release.
- `notas`: texto curto mostrado ao cliente.

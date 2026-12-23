# Mesa de Som Natal

Mesa de som do amigo secreto: toca as falas numa ordem fixa, com música de fundo que abaixa durante cada fala.

## Publicar no GitHub Pages

O workflow `.github/workflows/deploy-pages.yml` publica a cada push na `main` (ou manualmente em **Actions → Deploy Pages → Run workflow**). Antes de publicar, ele confere se todos os áudios citados no `index.html` existem.

Configuração única: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

Endereço: https://diego-espindola.github.io/brincadeira-de-natal/

Os nomes de arquivo diferenciam maiúsculas de minúsculas no GitHub Pages (`Camili.wav` ≠ `camili.wav`).

## Testar localmente

```bash
python3 -m http.server 8000
```

Abra `http://localhost:8000`. Use o Chrome: as falas são Ogg/Opus.

## Ajustes

As constantes ficam no início do `<script>` em `index.html`:

- `MUSICA_DURANTE_FALA`: fração do volume da música que fica enquanto alguém fala (0.05 = 5%).
- `VOLUME_MUSICA`, `VOLUME_FALA`, `VOLUME_ATENCAO`: volumes iniciais.
- `ROTEIRO`: ordem das rodadas, arquivo de áudio e texto exibido. `arquivo: null` = a pessoa lê ao vivo.

A página lembra a rodada atual se for recarregada; use "Recomeçar do início" para zerar.

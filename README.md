# Pokémon Battle Advanced — Tradução pt-BR (downloads)

Pacotes da tradução de fã para o **Pokémon Battle Advanced 0.9.0**. O código-fonte do patch fica no repositório privado.

- Jogo original: <https://thedaigan.itch.io/pba>
- **Instalador simples in-place:** `PBA-ptBR-0.9.0-simples.zip`
- **Applier/diff (Python 3.14+):** `PBA-ptBR-0.9.0.zip`
- **Android (APK traduzido):** release [v0.9.0-android-ptbr.1](https://github.com/RODXWEB/pba-ptbr-releases/releases/tag/v0.9.0-android-ptbr.1)

### Android: leia antes — perde o save

O APK traduzido é reassinado com chave nossa (não temos a do autor), então o Android
recusa instalar por cima do oficial (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). A única saída
sem root é desinstalar, e isso apaga o `user://`, que no Android é armazenamento privado
do app — não há como exportar o save antes sem root.

- ✅ Serve para **começar do zero** no Android.
- ✅ Com root: [CorePatch](https://github.com/LSPosed/CorePatch) instala por cima e mantém
  o save; ou backup de `/data/data/com.daigangames.pokemonprototype` → desinstalar →
  instalar → restaurar.
- ❌ Sem root, quem já joga perde o save. Use o patch no PC ou espere conseguir root.
- Exceções: nomes próprios/lugares/golpes/habilidades, IDs de tipo da Dex e teclas/controles.
- Versões futuras: use o applier com `--forcar` (aplica o que casar).
- Versões anteriores: veja as releases antigas (0.7.2).

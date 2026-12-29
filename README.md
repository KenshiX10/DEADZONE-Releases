# DEADZONE - Public Releases

Este repositório contém as versões públicas de DEADZONE.

## Como instalar

Descarrega o DEADZONE Launcher na página de releases e executa-o. O launcher consulta o `manifest.json` da última release estável, transfere o pacote de jogo necessário, verifica o SHA-256 e inicia o jogo.

## Assets de cada release

Cada release estável deve incluir:

- `manifest.json` - versão atual, requisitos mínimos do launcher e lista de pacotes.
- `DEADZONE-Game-vX.Y.Z.zip` - pacote do jogo; deve conter a pasta `Game/` na raiz do ZIP.

Não guardar os ZIPs de distribuição no histórico Git. Publicar os ficheiros como assets de GitHub Releases.

## Repositório de código

O código-fonte e as ferramentas de publicação estão no repositório privado `KenshiX10/DEADZONE`.

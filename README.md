# Prefeitura em Dia: dados e atualização automática

Repositório privado. Guarda o estado dos dados da coleta (banco e arquivos baixados, todos de fontes públicas) e roda a
atualização diária do site prefeituraemdia.com.br no GitHub Actions, às 6h, 12h e 18h de Brasília.

- O estado fica no release `estado`, arquivo `dados.tar.gz` (a cópia do dia anterior fica em `dados-anterior.tar.gz`).
- O código vem do repositório privado `renatobarros1976-ai/fiscalizacao-municipal` (chave de leitura `CODIGO_SSH`).
- A publicação vai para `prefeituraemdia/prefeituraemdia.github.io` (chave de escrita `SITE_SSH`).
- No computador: `python coleta/dados_nuvem.py baixar` antes de mexer nos dados e `enviar` depois.

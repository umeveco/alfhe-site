# ALFHE — Landing e Páginas Legais V2

Versão estática pronta para Railway e Meta.

## Estrutura

- `/` — landing com a arte aprovada do ALFHE;
- `/privacy/` — Política de Privacidade;
- `/terms/` — Termos de Uso;
- `/delete-data/` — instruções de exclusão;
- `/contact/` — contato;
- imagem do ALFHE aplicada também às páginas legais, com tratamento escurecido;
- impressão e salvamento em PDF;
- `Dockerfile` e `nginx.conf` prontos para Railway.

## Publicação

1. Extraia o ZIP.
2. Envie para o GitHub o conteúdo interno, não o ZIP.
3. Conecte o repositório `alfhe-site` ao Railway.
4. Aguarde o deploy.
5. Teste o domínio temporário do Railway.
6. Adicione `alfhe.ai` em Settings > Networking/Domains.
7. Configure os registros DNS indicados pelo Railway.

## URLs para a Meta

- Site: `https://alfhe.ai/`
- Política de Privacidade: `https://alfhe.ai/privacy/`
- Termos: `https://alfhe.ai/terms/`
- Exclusão de Dados: `https://alfhe.ai/delete-data/`
- Contato: `https://alfhe.ai/contact/`

## Observação jurídica

Os textos são modelos iniciais e devem receber revisão jurídica antes do uso definitivo em produção.

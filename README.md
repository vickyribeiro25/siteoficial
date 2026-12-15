# Vicky | V82 — publicação GitHub Pages

1. Envie o conteúdo desta pasta (não o ZIP inteiro) à raiz de publicação do repositório. Ative GitHub Pages na branch/pasta escolhida.
2. O site funciona inicialmente com os dados originais V80. O GitHub Pages não executa PHP.
3. Instale o pacote PHP V82 na hospedagem, com HTTPS, conforme o LEIA-ME do outro pacote.
4. Edite `metrics-config.js`: substitua a string vazia pela URL HTTPS real da API (`https://SEU-DOMINIO/api/metrics.php`). Faça commit. A API é pública, somente leitura, sem credenciais.
5. Vitória acessa `https://SEU-DOMINIO/admin/` no servidor PHP, cria a conta e publica o fechamento. O site do GitHub consulta a API quando aberto ou recarregado.
6. Não envie chaves, `setup.json`, `admin.json`, `history.json`, `attempts.json` ou arquivos de sessão ao GitHub.

Se a hospedagem PHP servir o site diretamente, não é necessário GitHub Pages: o pacote PHP já inclui a versão pública e consulta a API no mesmo domínio.

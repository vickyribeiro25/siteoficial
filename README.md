# Vicky Reis | Portfólio e Mídia Kit

Pacote consolidado para GitHub Pages com integração direta ao Supabase.

## Publicação
1. Extraia este ZIP. Não envie o ZIP ao GitHub.
2. Abra https://github.com/vickyribeiro25/siteoficial/upload/main
3. Envie todos os itens extraídos diretamente à raiz, preservando a pasta admin. O arquivo index.html deve ficar na raiz, com 10.411.539 bytes. Não crie um arquivo vazio nem renomeie o arquivo extraído.
4. Confirme em Commit changes. Em Settings > Pages, mantenha a configuração existente (branch main, raiz, se for a configuração em uso) e o domínio vickyreis.com.br.
5. Confira a publicação em https://github.com/vickyribeiro25/siteoficial/actions e abra https://vickyreis.com.br/.

## Administração
Acesse https://vickyreis.com.br/admin/ (ou use o parâmetro ?admin=1 na página pública). Utilize a conta já autorizada no Supabase. Valide a leitura pública e o fluxo de atualização mensal antes de considerar o site homologado.

## Arquitetura
O index e o painel consultam diretamente o mesmo projeto Supabase, tabela mediakit_monthly. O painel usa autenticação e verificação da autorização em mediakit_admins. Nenhum servidor PHP é necessário para esta versão. A chave publishable é pública; mantenha as políticas de acesso do Supabase habilitadas. Não publique senhas, tokens privados ou chaves service_role.

Os arquivos antigos Vitoria_V82_GitHub_Pages.zip, metrics-config.js e nojekyll (sem ponto) não são necessários para esta versão. Não é preciso apagá-los para publicar. A estrutura deste pacote preserva o HTML recuperado sem alterações, o painel e os arquivos visuais originais. A publicação e os testes autenticados são etapas posteriores.

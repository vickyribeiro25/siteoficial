# Vicky Reis | Portfólio e Mídia Kit · V86

Pacote candidato à publicação. Base funcional V85.6: HTML público, painel administrativo, artes e metadados preservados integralmente. Nenhum texto visível do site foi alterado nesta consolidação.

## Publicação no GitHub Pages

1. Extraia o ZIP. Não envie o ZIP em si nem uma pasta externa que contenha todos os itens.
2. Abra https://github.com/vickyribeiro25/siteoficial/upload/main e envie o conteúdo extraído diretamente à raiz, preservando a pasta `admin`.
3. Não renomeie `index.html`: o arquivo público deve ter exatamente 10.420.689 bytes. O arquivo `admin/index.html` deve ter 19.659 bytes. Confira também a presença de `.nojekyll` (com ponto) e `CNAME`. Se o upload pelo navegador omitir `.nojekyll`, crie esse arquivo vazio separadamente na raiz.
4. Clique em Commit changes. Em Settings > Pages, mantenha `main` e `/ (root)`, se já configurados, e o domínio `vickyreis.com.br`. Não altere o DNS sem evidência de problema.
5. Confira o workflow em https://github.com/vickyribeiro25/siteoficial/actions e teste https://vickyreis.com.br/ em janela anônima.

## Estrutura

- `index.html`: site público, navegação, galeria e mídia kit, com imagens e vídeos de cases incorporados.
- `admin/index.html`: painel administrativo (https://vickyreis.com.br/admin/).
- `CNAME`: domínio personalizado; `.nojekyll`: desativa o processamento Jekyll.
- `favicon.ico`, `favicon.png`, `favicon-16.png`, `favicon-32.png`, `favicon-48.png`, `favicon-64.png`: ícones originais.
- `vicky-compartilhamento.png`: imagem Open Graph de 1200 × 630 px.
- `README.md`: este guia.

## Manutenção das métricas

O site e o painel utilizam o mesmo projeto Supabase. O site lê a tabela `mediakit_monthly`; o painel utiliza autenticação e consulta `mediakit_admins` para verificar autorização. A chave publishable é pública; as políticas RLS do banco devem controlar efetivamente as permissões. Nunca coloque chaves secretas, service_role, senhas ou tokens privados no GitHub. A autenticação e a publicação real devem ser testadas por uma administradora autorizada. Na falha de atualização, o site distingue dados de referência de um fechamento já carregado na sessão; não pressupõe persistência do último fechamento entre sessões.

## Limpeza e aceite

`Vitoria_V82_GitHub_Pages.zip`, `metrics-config.js` e `nojekyll` sem ponto não fazem parte desta distribuição. Os dois HTML não referenciam `metrics-config.js` nem `metrics.php`. Não exclua arquivos do repositório antes de validar a publicação; após o aceite, os três itens legados podem ser removidos se não houver outro consumidor. Não é necessário contratar hospedagem PHP.

Checklist de produção: início e navegação; oito cases, imagens, vídeos e miniaturas; mídia kit Instagram/TikTok e os 19 indicadores; contato; login, edição, publicação e leitura pública do fechamento (sem alterar dados reais apenas para testar); capa de compartilhamento; HTTPS; desktop e mobile; desempenho online. Verifique os links externos. Os testes locais da V85.6 não substituem esse aceite. Em caso de regressão, restaure o commit anterior pelo histórico do GitHub. Preserve o domínio e o banco.

## Integridade da V86

SHA-256 de `index.html`: c30191dad1c9f5931f410a87b806e02ae142b4cb4c6ea8a399307f6c72725187

SHA-256 de `admin/index.html`: e73cf51c41bacc5bb6960b60fae1a0a5de144d7c5c9da09c33d0e993034ae099

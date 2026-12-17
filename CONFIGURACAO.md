# Configuração do perfil

## Visual

O perfil usa `README.md` na branch `main` do repositório público `Atlas436/Atlas436`. Edite `assets/banner.svg` e `assets/footer.svg` para ajustar arte e paleta. O cursor do banner respeita a preferência por movimento reduzido nos renderizadores compatíveis. Os três cartões de atividade ficam centralizados em uma linha quando há espaço. Em telas estreitas, podem quebrar para a linha seguinte.

## Dados e imagens

Os badges vêm do Shields.io. Os relatórios de perfil e linguagens vêm do GitHub Readme Stats. O relatório de sequência vem do GitHub Readme Streak Stats. Os cartões usam dados públicos e podem demorar a atualizar devido ao cache. O gráfico de linguagens descreve os repositórios públicos considerados pelo serviço. As seções de projetos e ferramentas se baseiam nos READMEs públicos de Pixel.OI, CatPlay+ e Cozy Ponto.

O workflow `cards.yml` atualiza diariamente os três SVGs publicados na branch `cards-output`. Ele mantém as proporções dos dados e aplica uma moldura comum de 320 × 200 aos três cartões. Se um serviço falhar, a execução preserva a última versão publicada.

## Cobra

O workflow `.github/workflows/snake.yml` roda diariamente às 03:24 UTC, aceita execução manual em Actions e roda ao alterar o próprio workflow na branch principal. Ele usa o `GITHUB_TOKEN` do repositório com permissão `contents: write` para gravar `snake.svg` na branch `output`. A branch é criada na primeira execução bem-sucedida. Se o SVG ainda não aparecer, abra Actions → Cobra de contribuições e confira os logs. Se as políticas do repositório bloquearem os Actions de terceiros ou a escrita na branch, ajuste as permissões aplicáveis. Nenhum token pessoal é necessário.

## Portfólio e redes

O perfil aponta para os repositórios públicos do Atlas no GitHub. Quando houver um portfólio externo ou uma rede profissional pública confirmada, acrescente os links à última seção do README. Use somente URLs que deseja divulgar.

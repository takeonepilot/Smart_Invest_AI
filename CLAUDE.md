# SmartInvest AI | Modernização 2026

Trabalhe na branch modernizacao-2026. A primeira entrega é uma demonstração local em português que permita a alguém abrir o painel, entender a evolução de uma carteira fictícia e compará-la com o Ibovespa em menos de um minuto. Implemente e teste essa entrega antes de iniciar as seguintes.

## Primeira entrega

1. Leia index.py, app.py, components/home.py, components/fixed_row.py, components/wallet.py, components/chatgpt.py, utils/functions.py, requirements.txt e Dockerfile. Identifique leituras e escritas no carregamento dos módulos e chamadas de rede ao iniciar. Use um diretório temporário e dados fictícios nos testes. Preserve os arquivos existentes em data/.
2. Mantenha Python e Dash. Crie um ambiente virtual limpo e escolha versões estáveis compatíveis do Python, Dash, dash-bootstrap-components, pandas, Plotly e SDK OpenAI. Confira a documentação e as migrações aplicáveis às versões escolhidas. Revise app.run_server, os pacotes antigos de componentes Dash, callbacks e operações de datas do pandas. Registre as versões testadas e valide as dependências com pip check.
3. Faça a aplicação iniciar sem credenciais. Crie uma carteira demonstrativa isolada e identificada na interface, com transações e cotações fictícias reproduzíveis. Carregue TradingView e OpenAI apenas quando o recurso correspondente for usado. Se um serviço falhar, mantenha a navegação disponível e informe a origem e a data da última cotação disponível. A demonstração deve funcionar offline após instalar as dependências.
4. Atualize a tela inicial para mostrar patrimônio, aportes líquidos, resultado em reais e um gráfico de carteira versus Ibovespa. Use reais e datas em pt-BR. Alinhe as séries pelo período disponível e explicite a metodologia de retorno. Teste um aporte sem variação de preço para garantir que ele não apareça como ganho. Evite exibir retorno quando os dados forem insuficientes.
5. Preserve as rotas /, /home, /wallet e /chatgpt. Verifique o painel em tela de celular e desktop. Garanta que a legenda, o seletor de período e o registro de operação sejam utilizáveis com toque e teclado.
6. Execute a aplicação, valide as rotas e os callbacks principais, registre uma compra e uma venda na demonstração e simule a ausência de rede e de chaves. Documente no README os comandos reproduzíveis para Windows PowerShell e Docker. Entregue os arquivos alterados, as versões verificadas, os testes executados e eventuais pendências. Faça commits pequenos na branch de trabalho.

## Próximas entregas

- Persistência. Substitua a gravação em CSV por transações em SQLite para uso local. Crie importação idempotente dos CSVs atuais, com backup e conferência de quantidades, custos e datas. Valide a importação repetida e a recuperação após falha.
- Chat de análise. Responda a perguntas sobre os dados exibidos, como “Quanto aportei no período?”. Faça o cálculo no aplicativo e use o modelo para explicar o resultado. Exiba período, origem e limitações dos dados. Torne o modelo configurável e mantenha chaves no servidor.
- Piloto público. Ofereça primeiro a demonstração com dados fictícios. Antes de receber carteiras reais de vários usuários, implemente autenticação e isolamento dos registros e do histórico de conversa. Meça se novos visitantes conseguem abrir a demonstração, selecionar um período e interpretar o gráfico. Use o resultado para decidir a próxima melhoria.

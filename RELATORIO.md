# Pradella Gestão — relatório de evolução (15/12/2026)

## Acessos
- Aplicativo com banco: https://pradella-app-production.up.railway.app/
- Treino isolado (GitHub Pages, se habilitado): https://meliinor.github.io/buffet-pradella/?demo=1
- Repositório: https://github.com/meliinor/buffet-pradella
- Testes automáticos: https://github.com/meliinor/buffet-pradella/actions

## Entregas
- Catálogo vermelho e branco com fotos, edição rápida, localização, tipo, unidade, conversão por caixa, margem e regras por convidado.
- Controles grandes de quantidades, passos de 1/10/50/100, digitação direta e contagem em lote.
- Planejamento, separação, carregamento, devolução e logística independentes.
- Reserva conservadora, alerta de faltas, estoque físico e externo, agenda de conflitos por período previsto.
- Kits personalizados, grupos por setor, duplicação de festas e lembretes de acessórios.
- Aluguéis e empréstimos com recebimento e devolução separados do patrimônio próprio.
- Identificação de responsável, veículo por material, roteiro e nome do operador.
- Transferência direta entre festas, perda/quebra e consumo, com saldo externo coerente.
- Voz/texto com prévia e resolução de ambiguidades; CSV/JSON do Notion com seleção e modo histórico que não reserva estoque.
- Cálculo por convidado apenas com regras cadastradas pelo usuário.
- PostgreSQL na Railway, autenticação Basic com senha forte em variável de ambiente, contas individuais opcionais em APP_USERS_JSON, revisão otimista, auditoria de salvamentos e backup JSON.
- Modo treino com dois eventos fictícios, estoque fictício e armazenamento independente do modo real.

## Testes
A suíte funcional foi executada sobre o código atual em ambiente JavaScript simulado: 69 verificações passaram (56 interface/lógica, 13 validação de servidor). Inclui reservas, separação sem baixa física, carga, retorno, perdas, consumo, transferências, conversão, importação, voz, datas, validação e renderização.
O GitHub Actions também confirmou sucesso dos jobs functional e browser em execução anterior: https://github.com/meliinor/buffet-pradella/actions/runs/49692394135. O teste browser usa Chromium/Playwright em viewport mobile e cobre navegação, edição do estoque, caixa, persistência, kit, aluguel, texto, baixa e agenda. A nova suíte de 69 foi adicionada após essa execução; o resultado da nova execução deve ser verificado no Actions.

## Segurança e operação
O modo treino usa a chave local pradella-demo-v2; não envia dados ao banco. Nenhuma festa real foi cadastrada, alterada ou importada nesta rodada. Não publicar nomes de clientes, estoque real, fotos ou credenciais no GitHub público.
A senha foi configurada em APP_PASSWORD no serviço Pradella App da Railway. Usuário: pradella. A senha não está no código. Para contas separadas, configurar APP_USERS_JSON no painel, com senhas fortes distintas; a conta compartilhada não identifica individualmente todos os funcionários. O registro de ator da auditoria é feito no servidor.

## Pendências reais
- Confirmar implantação mais recente, acesso HTTPS, autenticação e teste ponta a ponta com dois aparelhos e dados descartáveis; a consulta pública direta não esteve acessível a partir das ferramentas disponíveis.
- Fotografar e contar materiais reais; confirmar duplicidades e modelos; configurar unidades por caixa, consumíveis e regras de dimensionamento.
- Exportar e importar checklists antigos do Notion, preferencialmente em modo histórico; não há integração contínua.
- Testar câmera e reconhecimento de voz no celular da equipe.
- Definir contas individuais, perfis de permissão e procedimentos de backup/restauração.
- O banco atual usa um estado JSONB compartilhado com controle de revisão, não tabelas normalizadas por cada entidade. A resolução de conflitos ainda exige recarregar/exportar, não mescla automática.
- A agenda é estimativa conservadora; as reservas físicas incluem todas as festas abertas. A identificação do veículo é textual por item, sem rateio de um produto em vários veículos.
- GitHub Pages é demonstração/local; não usar para dados reais em equipe. A Railway pode cobrar pelo consumo.

## Como testar
1. Abrir o modo treino e entrar no Evento A.
2. Ajustar as taças na aba Estoque com +/− e caixa.
3. Escolher, separar, carregar, devolver parcialmente.
4. Registrar baixa, consumo (somente se marcado consumível) ou transferir ao Evento B.
5. Abrir Logística, salvar kit, registrar aluguel e ver Agenda.
6. Reiniciar o treino para repetir sem tocar no estoque real.

Histórico de versões do projeto:

# MAR2015
_Data de liberação: 28/03/2015_

**Nova funcionalidades:**

* Possibilidade de realizar build e deploy automatizado do projeto (integração contínua);
* Gerenciamento dos arquivos anexados;
* Regras de importação;
* Exibição do changelog do projeto.

_Correções:_

* Sem opção de realizar logoff no modo Login Como;
* Busca de agendamento por data;
* Problema na pesquisa dos termos de categoria, favorecido e meio de pagamento;
* Usuário logado acessa página de login;
* Erro na seleção de conta no fechamento do período;
* Sem seleção de moeda no cadastro de lançamento periódico;
* Dados do pagamento anterior de uma fatura;
* Lançamento de conta quitado mudando de status;
* Exclusão de movimentação não zera estoque;
* Erro ao selecionar uma movimentação sem lançamentos;
* Detalhe do orçamento não zerado ao clonar;
* Eventos do calendário nos dias errados;
* Validação de data de pagamento dos lançamentos da conta/cartão;
* Detalhes do orçamento ordenado pela descrição;
* Notificação por e-mail no início e fim dos eventos;
* Favorecido não setado na transferência entre contas;
* Transferência não apaga a busca de lançamentos realizada;
* Porcentagem não mostrada para orçamentos previstos.

_Melhorias:_

* Exibição das informações sobre o arquivo OFX;
* Edição do código monetário na importação dos arquivos OFX;
* Inclusão de opção do sistema para notificar via e-mail;
* Notificação de quantidades de agendamentos com alerta no dia;
* Total dos detalhes do orçamento;
* Saldo disponível no limite dos cartões no Saldo Atual das Contas;
* Envio de e-mail usando o serviço SendGrid;
* Mostrar cotação da moeda padrão nas faturas abertas;
* Valores padrão para pagamento em débito em conta da fatura;
* Inclusão de marca favorita para os itens de despensa;
* Gerar orçamento a partir de um Resumo Mensal da Conta;
* Inclusão de tela de confirmação de quitação de fatura;
* Simplificação da tela de cadastro Banco, Categoria, Meio de Pagamento, Moeda, Despensa, Unidade de medida e Categoria de Documentos;
* Ícone de informação sobre os lançamentos;
* Otimizações diversas no código.

# DEZ2014
_Data de liberação: 25/12/2014_

_Nova funcionalidades:_

* Orçamento do Período;
* Panorama dos Lançamentos da Fatura;
* Parcelamento da fatura do cartão;
_Correções:_

* Erro ao realizar transferência;
* Erro ao quitar fatura por débito em conta;
* Fechamento de fatura gerando mensalidade de despesas encerradas;
* Quantitativo de itens nas listagens;
* Palavra null no e-mail de notificação;
* Sem opção de atualizar a data de vencimento da fatura;
* Permitir mudar moeda de despesas fixas de contas cartão;
* Editar conta para despesas suspensas;
* Opções do sistema não preenchidos para novos usuários.
_Melhorias:_

* Unificação das interfaces de gerenciamento de lançamentos da conta e do cartão;
* Unificação da importação dos lançamentos de conta e de cartão;
* Melhoria na criptografia da senha do usuário;
* Estimativa de gastos futuros para parcelamentos e despesas fixas no Panorama dos Lançamento da Conta;
* Remoção de opções do sistema não utilizadas para fatura do cartão;
* Sigla ao lado do nome da unidade de medida;
* Exibição dos limites dos cartões de crédito do resumo Saldo Atual das Contas;
* Definição dos status AGENDADO, REGISTRADO e QUITADO para lançamentos da conta e do cartão;
* Melhorias na interface do sistema usando Bootstrap;
* Melhorias visuais na Fatura do Cartão e reorganização dos menus.
**Observações:**

A partir desta versão o projeto trabalha com JDK 8 e Tomcat 8, não sendo mais compatível com o JDK de versões anteriores.

# SET2014
_Data de liberação: 28/09/2014_

_Novas funcionalidades:_

* Cadastro de faturas antigas.
_Melhorias:_

* Notificação de agendamento/tarefa por e-mail;
* Criação de fatura ao cadastrar um cartão;
* Pesquisa dentro de categorias, favorecidos e meios de pagamentos;
* Interface unificada para pesquisa de lançamentos de conta e cartão;
* Remover opção de saldo anterior na pesquisa de lançamentos;
* Sem restrição de cadastro de mensalidades com períodos iguais;
* Limpeza no registro de movimentações dos itens de despensa;
* Reativar despesas fixas e parcelamentos.
_Correções:_

* Panorama dos parcelamentos estimar a partir da data de fechamento da fatura;
* Novas parcelas aparecem agendadas;
* Problema ao salvar lançamento com importação associada;
* Erro de validação do CEP;
* Resumo Mensal de Contas não exibe todos os períodos;
* Erro na exclusão de despensas;
* Encerrar automaticamente lançamento parcelado;
* Não editar o nº da parcela;
* Opção de informar valor mínimo da fatura antiga;
* Erro na substituição e exclusão do cartão;
* Exclusão de lançamento importado não processa busca;
* Moeda não aparece na importação de lançamentos da conta;
* Erro ao visualizar fatura sem moeda em dólar;
* Ativação/desativação do cartão não afeta conta vinculada;
* Reprocessar mesmo arquivo não atualiza lançamentos importados;
* Erro na validação das opções do sistema;
* Sem opção de desamarcar notificação de agendamentos de previsão.
# JUL2014.2
_Data de liberação: 13/07/2014_

_Melhorias:_

* Estimativa de gasto futuro para o Panorama de Lançamento das Contas;
_Correções:_

* Sem opção de cadastrar novas parcelas/mensalidades em caso de exclusão;
* Erro ao tentar registrar um pagamento inexistente;
* Data da parcela igual a data de vencimento da 1ª parcela;
* Manter a data de pagamento em lançamentos do cartão na mesclagem;
* Atualizar data de pagamento para lançamento do cartão importados;
* Reprocessar busca não funciona na importação de lançamentos;
* Não tem opção para quebrar vínculo com lançamento periódico;
* Permitir histórico misto de lançamentos;
* Gráfico em barra no limite do espaço;
# JUL2014.1
_Data de liberação: 05/07/2014_

_Novas funcionalidades:_

* Importação de lançamentos do cartão.
_Melhorias:_

* Limite para lista de fechamentos no Resumo Mensal de Contas;
* Adição e remoção de lançamentos da fatura;
* Vinculação de lançamentos existentes com lançamentos periódicos;
* Mesclar dados de parcelas/mensalidades com lançamentos existentes;
* Inclusão de campo para código da moeda;
* Inclusão de campo para o número de cartão de crédito;
* Pequenas melhorias em funcionalidades diversas.
_Correções:_

* Valor pago a maior da fatura;
* Fechamento da fatura não gera lançamentos periódicos seguintes;
* Pequenas correções em funcionalidades diversas.
# JUL2014
_Data de liberação: 25/06/2014_

_Novas funcionalidades:_

* Formulário de contato com o administrador do sistema.
_Melhorias:_

* Inclusão de campos de parcelas/mensalidades;
* Impedir parcelas/mensalidades duplicados;
* Reorganização das opções de menu;
* Remover colunas de totais para favorecidos e meios de pagamento no resumo mensal das contas;
* Indicação que o lançamento periódico possui anexo;
* Mostrar as informações do arquivo OFX ao processar.
_Correções:_

* Indicação uniforme por ícones na listagem de lançamentos;
* Campo 'CPF/CNPJ' editável em favorecidos desativados;
* Parcela valor 0 aparecendo na descrição dos lançamentos da fatura;
* Perda de referência de favorecido desativado;
* Exibir somente registros ativos nos combos;
* Opção de ajustar as datas de vencimento e pagamento;
* Lançamentos duplicados ao reabrir e fechar período;
* Erro no título do Panorama das Despesas Fixas;
* Erro no cálculo de conversão no panorama de despesas fixas;
* Erro com os lançamentos do cartão no panorama das despesas fixas.
# JUN2014
_Data de liberação: 31/05/2014_

_Correções:_

* Duplicação de lançamentos;
* Limite na listagem de lançamentos.
_Melhorias:_

* Alteração de atributos em lote;
* Refinamento das buscas de lançamentos do cartão;
* Aprimoramentos no cadastro de contas;
* Aprimoramentos no cadastro de cartão de crédito;
* Aprimoramentos no cadastro de lançamentos do cartão;
* Aprimoramentos na rotina de arquivamento de contas;
* Aprimoramentos nas funcionalidades da movimentação de lançamentos;
* Ajustes finos na interface de fatura do cartão.
# MAI2014.1
_Data de liberação: 10/05/2014_

_Novas funcionalidades:_

* Panorama das Despesas Fixas.
_Correções:_

* Notificação de agendamento;
* Erro na auditoria da agenda;
* Erro no ajax do pagamento de parcelas/mensalidades;
* Remoção dos campos sensíveis do cadastro de cartão de crédito.
# MAI2014
_Data de liberação: 23/04/2014_

_Novas funcionalidades:_

* Despesas fixas e parceladas (Lançamentos Periódicos);
* Resumo Panorama dos Parcelamentos.
_Melhorias:_

* Acesso mais rápido às opções do sistema pelo usuário;
* Acesso mais rápido às informações da conta do usuário;
* Ordenação dos agrupamentos de lançamentos da conta por categoria, favorecido e meio de pagamento;
* Fim do histórico de abertura e fechamento de contas;
* Recurso "Lembrar sessão" do usuário.
# MAR2014.2
_Data de liberação: 06/04/2014_

_Correções_

* Erro na atualização de agendamentos previstos;
* Importação individual de lançamento não seta categoria padrão;
* Erro no fechamento em lote de período;
* Erro ao visualizar resumos de contas poupanças;
* Erro na exclusão de documentos.
* Melhorias
* Melhorias na busca de categorias, favorecidos, meios de pagamento e moedas;
* Meio de pagamento como opção do sistema;
* Inclusão de CPF/CNPJ do favorecido;
* Inclusão de valor padrão de conversão para o cadastro de moedas;
* Categoria, favorecido e meio de pagamento padrão são definidos para lançamentos importados.
# MAR2014.1
_Data de liberação: 22/03/2014_

_Novas funcionalidades:_

* Importação de lançamentos de contas poupanças;
_Correções:_

* Erro na exclusão de moedas;
* Contas inativas/arquivadas no Resumo Mensal de Contas;
* Erro na atualização dos lançamentos previstos;
* Lançamentos importados sem categoria padrão;
* Erro no cadastro de endereço e telefone.
_Melhorias:_

* Desfazer o último registro de compra/consumo de itens de despensa;
* Alterar a unidade de medida de itens de despensa sem movimentação;
* Gráficos no Resumo Mensal de Contas.
# MAR2014
_Data de liberação: 01/03/2014_

_Novas funcionalidades:_

* Agenda de compromissos e tarefas;
* Calendário de visualização de lançamentos futuros;
* Informações pessoais do usuário.
_Correções:_

* Fatura não tratar valor pago a maior.
_Melhorias:_

* Saldo anterior no panorama de lançamentos da conta;
* Agrupamento somente por categorias no panorama de lançamentos da conta.
# DEZ2013.4
_Data de liberação: 02/02/2014_

_Novas funcionalidades:_

* Resumo Mensal das Contas.
_Correções:_

* Erros diversos ao utilizar o recurso 'Logar como usuário';
* Confusão com a data de quitação de um lançamento do cartão;
_Melhorias:_

* Melhorias diversas no agrupamento de lançamentos da conta.
# DEZ2013.3
_Data de liberação: 19/01/2014_

_Correções:_

* Identificação de lançamentos vinculados à faturas;
* Impedimento de exclusão de contas.
_Melhorias:_

* Administrador pode utilizar credenciais de um usuário do sistema para fins de auditoria;
* Relatório quantitativo da atividade do usuário no momento da exclusão de sua conta no sistema.
# DEZ2013.2
_Data de liberação: 04/01/2014_

_Nova funcionalidades:_

* Resumo: Panorama dos Lançamentos do Cartão.
_Correções:_

* Importação individual de lançamentos;
* Erros na duplicação de lançamentos do cartão, e geração de faturas futuras;
* Erro no fechamento da fatura.
_Melhorias:_

* Indicação de anexo e vínculo nos lançamentos de conta e de cartão.
# DEZ2013.1
_Data de liberação: 22/12/2013_

_Correções:_

* Lançamentos do cartão não eram encontrados;
* Confusão entre data após movimentação de lançamentos do cartão;
* Buscas salvas de lançamentos de cartão aparecer na listagem de lançamentos de conta;
* Impedido a movimentação de lançamentos de cartão quando os mesmos estavam vinculados a uma fatura;
* Impedido a adição de lançamentos já vinculados a outras faturas.
_Melhorias:_

* Reprocessar a busca na exibição da fatura do cartão;
* Cadastrar lançamento do cartão e vincular na fatura atual ou futura;
* Copiar lançamentos do cartão para fatura atual ou futura;
* Duplicar lançamentos do cartão para fatura atual ou futuras.
# DEZ2013
_Data de liberação: 10/12/2013_

_Novas funcionalidades:_

* Cadastro de documentos pessoais de identificação do usuário;
* Saldo atual das contas;
* Lançamentos do cartão de crédito;
* Fatura do cartão.
_Correções:_

* Erro no envio de e-mail;
* Criar registros de arquivos anexados na base sem necessidade;
* Erro ao processar arquivo OFX sem carregar o arquivo;
* Validação da data de pagamento dos lançamentos.
_Melhorias:_

* Exclusão de contas;
* Cadastro de cartão de crédito;
* Opções de exibir as buscas realizadas;
* Opção para escolher o tipo de supressão de texto no sistema;
* Opção para indicar se um item de despensa é perecível. Se não for não há a obrigatoriedade de preencher data de validade.
# SET2013.1
_Data de liberação: 14/09/2013_

_Correções:_

* Dificuldade de distinguir lançamento importado;
* Erro na geração de lançamentos da conta.
_Melhorias:_

* Arrumação dos componentes na tela de registro de compra/consumo de item de despensa;
* Previsão de lançamento de conta agrupado por favorecido e meio de pagamento;
* Registro histórico de previsão de lançamento de conta.
# SET2013
_Data de liberação: 31/08/2013_

_Novas funcionalidades:_

* Movimentação de lançamentos (mover, copiar, duplicar, transferir, excluir);
* Salvamento de buscas de lançamento.
_Correções:_

* Possibilidade de excluir lançamentos quitados;
* Erro de validação no cadastro de favorecidos;
* Erro de acesso ao cadastro de lançamento de contas.
_Melhorias:_

* Indicativo de anexo e importação na exclusão de lançamento;
* Exibir e ocultar contas inativas.
# JUL2013.3
_Data de liberação: 22/08/2013_

_Novas funcionalidades:_

* Exclusão de contas não vinculadas com nenhum outro módulo.
_Correções:_

* Importação de lançamentos anteriores à data de abertura da conta;
* Pegar o último dia do período anterior na reabertura de período;
* Sobrescrever descrição personalizada do lançamento ao vincular um lançamento importado;
* Exibição das contas ativas na previsão de lançamentos das contas;
* Ordenação das categoria de documento;
* Validação de data no fechamento de período.
_Melhorias:_

* Busca por nome do documento.
# JUL2013.2
_Data de liberação: 03/08/2013_

_Novas funcionalidades:_

* Importação de lançamentos bancários.
# JUL2013.1
_Data de liberação: 19/07/2013_

_Novas funcionalidades:_

* Arquivo morto de contas.
_Correções:_

* Exclusão de lançamentos da conta com anexo.
# JUL2013
_Data de liberação: 27/06/2013_

_Novas funcionalidades:_

* Auditoria do sistema;
* Opções do sistema;
* Visualização dos dados restrito para cada usuário do sistema;
* Relatório de previsão de lançamentos da conta.
_Melhorias:_

* Efetuar registro do usuário;
* Recuperar senha do usuário;
* Reorganização do módulo Despensa e introdução de diversas melhorias;
* Lançamentos da conta;
* Abertura e fechamento de conta;
* Melhorias de performance na aplicação;
* Melhorias na arquitetura da aplicação.
# JAN2013.1
_Data de liberação: 11/02/2013_

_Correções:_

* Corrigido problema com o cálculo do saldo quando o fechamento ocorre de um ano para o outro;
* Erro ao logar no sistema depois de um certo tempo de inatividade.
_Melhorias:_

* Melhorias de performance na aplicação.
_Módulos removidos:_

* Planejamento de Período.
# JAN2013
_Data de liberação: 31/12/2012_

_Novas funcionalidades:_

* Movimentação de lançamentos (mover, copiar e duplicar);
* Fechamento de períodos;
* Abertura e fechamento de contas;
* Histórico de abertura e fechamento de contas;
* Histórico de reabertura de períodos de lançamento.
_Correções:_

* Listagem não é atualizada;
* Lançamentos em períodos fechados.
_Melhorias:_

* Visões de lançamentos por conta;
* Agrupamento de lançamentos por categoria, favorecido e meio de pagamento;
* Mudança no visual de listagem de lançamentos.
# NOV2012.1
_Data de liberação: 09/11/2012_

_Novas funcionalidades:_

* Resumos gráficos de despensa;
_Correções:_

* Ícones no sistema;
* Atualização dos gastos no planejamento de período;
* Visualização de itens de despensa na lista de compras;
* Indicação de estoque de itens de despensa arquivados.
# NOV2012
_Data de liberação: 19/10/2012_

_Novas funcionalidades:_

* Despensa / Estoque;
_Melhorias:_

* Salva a conta selecionada na busca de lançamentos;
* Interface melhor adaptada para uso em tablets;
* Implementar data de lançamento duplicado por dia, mês ou ano.
# SET2012
_Data de liberação: 01/09/2012_

_Funcionalidades:_

* Gerenciamento de documentos;
* Registro de usuários;
* Recuperação de senha.
_Melhorias:_

* Recalcular gastos na edição de lançamentos;
* Mover lançamentos para outras categorias;
* Liberado o upload de qualquer tipo de arquivo;
* Anexo para lançamento até 16 MB;
* Exibição do lançamento na tela de duplicar.
_Correções:_

* Lentidão na pesquisa de lançamento com anexo grande.
# AGO2012
_Data de liberação: 03/08/2012_

_Melhorias:_

* Saldo remanescente no planejamento de período;
* Mover lançamentos na exclusão de categorias;
* Visualização de dados de todos os usuários para usuários ADMIN.
_Funcionalidade removida:_

* Tarefas.
# JUL2012.1
_Data de liberação: 07/07/2012_

_Correções:_
* Erros detectados no cadastro de lançamento e período de lançamento na versão anterior.
# JUL2012
_Data de liberação: 30/06/2012_

_Correções:_

* Transferência de lançamento.
_Melhorias:_

* Remoção de compras com cartão;
* Remoção de contas a pagar e receber;
* Planejamento de período com lançamentos agendados;
* Descrição customizada para planejamentos de período;
* Melhorias internas no sistema.
_Funcionalidades:_

* Salvamento de buscas de lançamentos;
* Informação sobre lançamentos agendados e tarefas em andamento.
# JUN2012
_Data de liberação: 29/05/2012_

_Novas funcionalidades:_

* Lista de tarefas;
* Planejamento de período.
_Melhorias:_

* Tipos de conta (CORRENTE/POUPANCA/CARTAO);
* Vincular cartão de crédito à uma conta do tipo CARTAO;
* Transferência de lançamentos no módulo Lançamento;
* Edição de lançamentos de períodos fechados.
# MAI2012.2
_Data de liberação: 22/04/2012_

_Nova funcionalidades:_

* Cartão de crédito;
* Compras com cartão de crédito.
_Melhorias:_

* Mais estabilidade no sistema;
* Melhoria nas buscas do usuário e administrador.
_Módulos concluídos:_

* Bancos;
* Categorias;
* Favorecidos;
* Meios de Pagamento;
* Contas;
* Cartão de crédito;
* Usuários.
# MAI2012.1
_Data de liberação: 14/04/2012_

_Novas funcionalidades:_

* Restrição de dados por usuário.
_Modificações internas:_

* Remoção da recursos de log de transações.
_Melhorias:_

* Melhoria nas buscas no sistema.
# MAI2012
_Data de liberação: 07/04/2012_

_Novas funcionalidades:_
* Duplicar lançamentos;
* Exclusão de conta bancária;
* Período de lançamento.
# ABR2012
_Data de liberação: 31/03/2012_

* Módulos a concluir por completo:

* Categorias;
* Bancos;
* Meios de pagamento;
* Favorecidos.
_Módulos a ajustar:_

* Lançamento;
* Contas a pagar e receber;
* Contas bancárias.
_Módulo a especificar:_

* Período de lançamento;
* Orçamento;
* Pagamento.
# MAR2012
_Data de liberação: 29/02/2012_

_Implementação inicial do seguintes módulos:_
* Banco;
* Categoria;
* Conta;
* Contas a Pagar e Receber;
* Favorecido;
* Fechamento;
* Lançamento;
* Meio de Pagamento;
* Usuário.
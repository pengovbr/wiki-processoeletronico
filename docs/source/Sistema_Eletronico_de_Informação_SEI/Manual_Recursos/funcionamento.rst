Como a auditoria funciona
=========================

Onde o SEI guarda o que acontece
--------------------------------

.. list-table::
   :header-rows: 1
   :widths: 14 14 28 16 14 14

   * - Fonte
     - Tabela
     - O que registra
     - Quando grava
     - Onde ver na tela
     - Retenção
   * - Andamentos do processo
     - atividade, tarefa, atributo_andamento
     - Criação, inclusão de documento, envio, recebimento, conclusão, assinatura, mudança de nível de acesso, credenciais, acesso externo, exclusão e cancelamento.
     - Sempre
     - Processo > Consultar Andamento
     - Permanente
   * - Auditoria do SEI
     - infra_auditoria (base do SEI)
     - Quem, quando, IP, navegador, unidade, emulador, dados da requisição (senhas omitidas) e dados da operação.
     - Só para recurso em regra de auditoria ativa e com chamada de auditoria no código
     - Infra > Auditoria
     - Permanente, salvo arquivamento em base separada
   * - Auditoria do SIP
     - infra_auditoria (base do SIP)
     - Mesmo formato, para usuários, perfis, permissões, sistemas e regras.
     - Só para recurso em regra ativa do sistema SIP
     - SIP, Infra > Auditoria
     - Permanente
   * - Controle de visualização
     - auditoria_protocolo
     - Marca que o usuário já abriu o processo ou documento no dia, para gravar uma linha só na auditoria.
     - Com as regras de visualização ativas
     - Nenhuma
     - Temporária: o agendamento apaga os dias anteriores
   * - Versões de documento
     - versao_secao_documento
     - Cada salvamento do editor, com usuário, unidade, data e conteúdo.
     - Sempre
     - Documento > Versões do documento
     - Permanente
   * - Assinaturas
     - assinatura
     - Assinante, CPF, unidade, forma (senha, certificado, SSO) e se a assinatura segue válida.
     - Sempre
     - Árvore do processo, bloco de assinaturas do documento
     - Permanente
   * - Logins
     - login (base do SIP)
     - Entrada em cada sistema, com IP, navegador, emulador e SSO.
     - Sempre
     - SIP > Acessos
     - 90 dias (parâmetro SIP_TEMPO_DIAS_HISTORICO_ACESSOS)

Como a gravação funciona
------------------------

Um recurso só aparece em Infra > Auditoria quando duas condições valem juntas: ele está em uma regra de auditoria ativa (SIP > Regras de Auditoria) e o código do SEI chama a auditoria para ele. A coluna "Grava" do índice indica a segunda condição; a coluna "Regra nativa" indica em qual regra da instalação ele já vem.

As regras ficam no SIP. Ao salvar uma regra, o SIP a replica para o SEI, e o agendamento replicarRegrasAuditoriaSEI repete a cópia todo dia. O SEI guarda a lista de recursos auditados em cache, então uma regra nova pode levar o tempo do cache para começar a valer.

Auditoria só olha para frente: ligar uma regra hoje não recupera o que aconteceu antes. Por isso vale deixar ativas, desde a implantação, as regras nativas Geral, Visualização de Processos, Visualização de Documentos, Acessos e Usuários Externos e Gestão Documental.

O IP gravado é o do usuário quando o proxy repassa o cabeçalho X-Forwarded-For. Sem esse cabeçalho, todas as linhas trazem o IP do proxy.

A tela Infra > Auditoria busca o campo Recurso pelo nome exato e os campos Requisição e Operação por palavras soltas. Para achar um processo, use o número interno (id_procedimento, visível no endereço da tela do processo) e confira o número na coluna Operação, porque a busca por 116 também traz 1160.

.. _ativar-regra:

Como ativar uma regra de auditoria
----------------------------------

A regra precisa estar ativa antes do fato: a auditoria não recupera o que aconteceu antes de ser ligada.

1. Entre no SIP com perfil de administração e abra o menu Regras de Auditoria.
2. Em Órgão do Sistema e Sistema, escolha o sistema (SEI ou SIP) e clique em Pesquisar.
3. Para ligar uma regra desativada, clique no ícone Reativar Regra de Auditoria da linha.
4. Para cobrir um recurso que nenhuma regra tem, clique em Alterar Regra de Auditoria (ou em Nova), use a lupa Selecionar Recursos do campo Recursos, marque o recurso e salve.
5. Ao salvar, o SIP copia a regra para o SEI. A regra passa a valer quando o cache do SEI expira; para conferir no banco, use a consulta C17.


   * - SIP
     - ``permissao_atribuir_em_bloco``
     - Geral

Regras recomendadas
-------------------

A auditoria só registra o que acontece depois que a regra é ligada. Por isso, deixe ativas desde a implantação as regras nativas Geral, Visualização de Processos, Visualização de Documentos, Acessos e Usuários Externos e Gestão Documental.

O envio do processo para outra unidade fica registrado no andamento do processo (cenário C05), e não em Infra > Auditoria.

Abrir o mesmo processo ou documento várias vezes no mesmo dia gera um único registro, na primeira abertura.

Para saber se um recurso grava auditoria, consulte a coluna "Grava" do :doc:`indice`.

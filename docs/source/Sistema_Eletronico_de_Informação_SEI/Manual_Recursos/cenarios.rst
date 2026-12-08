Cenários de auditoria
=====================

Cada cenário traz o caminho na tela, os campos a preencher, o que precisa estar ligado antes do fato e a consulta SQL equivalente, para quem tem acesso ao banco.

.. _parametros-sql:

Antes de rodar as consultas
---------------------------

As consultas são de MySQL e foram conferidas em banco localhost. Elas não têm valores fixos: usam as variáveis abaixo. Troque os valores pelos do caso auditado, execute este bloco uma vez e, na mesma conexão, execute a consulta do cenário. Cada consulta usa só as variáveis de que precisa.

* ``@nup``: número do processo, como aparece no SEI.
* ``@documento``: número SEI do documento.
* ``@usuario``: sigla de login do usuário.
* ``@inicio`` e ``@fim``: período. Quanto menor, mais rápida a consulta na auditoria.

.. code-block:: sql

   SET @nup = '99990.000026/2026-57';        -- número do processo
   SET @documento = '0000067';               -- número SEI do documento
   SET @usuario = 'sigla.usuario';           -- sigla do usuário
   SET @inicio = '2026-11-01 00:00:00';
   SET @fim = '2026-11-30 23:59:59';

Leitura e acesso
----------------

C01. Quem abriu o processo?
~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Recurso
     - ``procedimento_visualizar``
   * - Operação
     - ``IdProtocolo = <id_procedimento>``
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Visualização de Processos** ativa (ver :ref:`ativar-regra`).

.. admonition:: Atenção
   :class: attention

   Uma linha por usuário, processo e dia. Abrir pela lista, pela pesquisa ou por link conta igual, porque todas montam a árvore do processo.

.. code-block:: sql

   SELECT a.dth_acesso, a.sigla_usuario, a.nome_usuario, a.sigla_unidade, a.ip, a.sigla_usuario_emulador
   FROM protocolo p
   JOIN infra_auditoria a ON a.recurso = 'procedimento_visualizar'
    AND a.operacao LIKE CONCAT('%IdProtocolo = ', p.id_protocolo, CHAR(10), '%')
   WHERE p.protocolo_formatado = @nup
     AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

C02. Quem abriu, baixou ou imprimiu documentos do processo?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Recurso
     - ``documento_visualizar, documento_download_anexo ou documento_imprimir_web (um por pesquisa)``
   * - Requisição
     - ``<id_documento>``
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regras **Visualização de Documentos**, **Geral** ativas (ver :ref:`ativar-regra`). Visualização de Documentos cobre abrir e baixar; Geral cobre imprimir.

.. admonition:: Atenção
   :class: attention

   Abrir e baixar geram uma linha por usuário, documento, versão e dia.

.. code-block:: sql

   SELECT a.dth_acesso, a.recurso, pd.protocolo_formatado AS documento, a.sigla_usuario, a.sigla_unidade, a.ip
   FROM protocolo p
   JOIN documento d ON d.id_procedimento = p.id_protocolo
   JOIN protocolo pd ON pd.id_protocolo = d.id_documento
   JOIN infra_auditoria a ON a.recurso IN ('documento_visualizar', 'documento_visualizar_conteudo_assinatura',
                                           'documento_download_anexo', 'documento_imprimir_web')
    AND (a.operacao LIKE CONCAT('%IdProtocolo = ', d.id_documento, CHAR(10), '%')
         OR a.requisicao LIKE CONCAT('%[id_documento] => ', d.id_documento, CHAR(10), '%'))
   WHERE p.protocolo_formatado = @nup
     AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

C03. Quem gerou PDF ou ZIP do processo?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Recurso
     - ``procedimento_gerar_pdf ou procedimento_gerar_zip``
   * - Operação
     - ``IdProcedimento = <id_procedimento>``
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Geral** ativa (ver :ref:`ativar-regra`).

.. admonition:: Atenção
   :class: attention

   Grava quando o arquivo é gerado; abrir a tela de geração não grava. A operação lista cada documento incluído no arquivo. O PDF de um documento só usa o mesmo recurso.

.. code-block:: sql

   SELECT a.dth_acesso, a.recurso, a.sigla_usuario, a.sigla_unidade, a.ip,
          (LENGTH(a.operacao) - LENGTH(REPLACE(a.operacao, 'IdDocumento =', ''))) / LENGTH('IdDocumento =') AS documentos
   FROM protocolo p
   JOIN infra_auditoria a ON a.recurso IN ('procedimento_gerar_pdf', 'procedimento_gerar_zip')
    AND a.operacao LIKE CONCAT('%IdProcedimento = ', p.id_protocolo, CHAR(10), '%')
   WHERE p.protocolo_formatado = @nup
     AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

C04. Quem imprimiu um documento?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Recurso
     - ``documento_imprimir_web``
   * - Requisição
     - ``<id_documento>``
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Geral** ativa (ver :ref:`ativar-regra`).

.. admonition:: Atenção
   :class: attention

   Só o botão Imprimir do SEI grava. Impressão pelo navegador aparece apenas como visualização (C02).

.. code-block:: sql

   SELECT a.dth_acesso, a.sigla_usuario, a.sigla_unidade, a.ip
   FROM protocolo pd
   JOIN infra_auditoria a ON a.recurso = 'documento_imprimir_web'
    AND a.requisicao LIKE CONCAT('%[id_documento] => ', pd.id_protocolo, CHAR(10), '%')
   WHERE pd.protocolo_formatado = @documento
   ORDER BY a.dth_acesso;

Histórico do processo
---------------------

C05. Por onde o processo passou e o que aconteceu nele?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › processo › Consultar Andamento

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Exibição
     - histórico completo

:Pré-requisito: nada a ativar. Andamentos são gravados sempre.

.. admonition:: Atenção
   :class: attention

   Andamento registra ações, não leituras. Na consulta, os marcadores @...@ da tarefa são trocados pelos valores da coluna detalhes.

.. code-block:: sql

   SELECT at.dth_abertura, un.sigla AS unidade, us.sigla AS usuario, t.nome AS tarefa,
          (SELECT GROUP_CONCAT(CONCAT(aa.nome, '=', aa.valor) SEPARATOR '; ')
             FROM atributo_andamento aa WHERE aa.id_atividade = at.id_atividade) AS detalhes
   FROM protocolo p
   JOIN atividade at ON at.id_protocolo = p.id_protocolo
   JOIN tarefa t ON t.id_tarefa = at.id_tarefa
   JOIN unidade un ON un.id_unidade = at.id_unidade
   LEFT JOIN usuario us ON us.id_usuario = at.id_usuario_origem
   WHERE p.protocolo_formatado = @nup
   ORDER BY at.dth_abertura, at.id_atividade;

Criação e alteração
-------------------

C06. Quem criou o processo e cada documento?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › processo › Consultar Andamento

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Andamentos
     - "Processo gerado", "Gerado documento" e "Registro de documento externo"
   * - Dados do formulário
     - SEI > Infra > Auditoria, recurso procedimento_gerar, documento_gerar ou documento_receber

:Pré-requisito: regra **Geral** ativa (ver :ref:`ativar-regra`). Quem e quando ficam sempre no andamento. A regra Geral só é preciso para ver os dados preenchidos no formulário.

.. admonition:: Atenção
   :class: attention

   Em documento externo, a data de geração é a informada pelo usuário; a data de inclusão é a do registro no SEI.

.. code-block:: sql

   SELECT p.protocolo_formatado, p.sta_protocolo, p.dta_geracao, p.dta_inclusao, us.sigla AS gerador, un.sigla AS unidade
   FROM protocolo p
   JOIN usuario us ON us.id_usuario = p.id_usuario_gerador
   JOIN unidade un ON un.id_unidade = p.id_unidade_geradora
   WHERE p.protocolo_formatado = @nup
      OR p.id_protocolo IN (SELECT d.id_documento FROM documento d JOIN protocolo pp ON pp.id_protocolo = d.id_procedimento
                            WHERE pp.protocolo_formatado = @nup)
   ORDER BY p.id_protocolo;

C07. Quem editou o texto de um documento?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › documento › Versões do documento

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Mostra
     - cada versão com usuário, unidade e data; permite comparar duas versões

:Pré-requisito: nada a ativar. Versões são gravadas sempre.

.. admonition:: Atenção
   :class: attention

   Uma versão por salvamento. Documento externo não tem versões; vale o andamento "Arquivo anexado" e a auditoria de documento_alterar_recebido.

.. code-block:: sql

   SELECT v.versao, v.dth_atualizacao, us.sigla AS usuario, un.sigla AS unidade, COUNT(*) AS secoes_alteradas
   FROM protocolo pd
   JOIN secao_documento s ON s.id_documento = pd.id_protocolo
   JOIN versao_secao_documento v ON v.id_secao_documento = s.id_secao_documento
   JOIN usuario us ON us.id_usuario = v.id_usuario
   JOIN unidade un ON un.id_unidade = v.id_unidade
   WHERE pd.protocolo_formatado = @documento
   GROUP BY v.versao, v.dth_atualizacao, us.sigla, un.sigla
   ORDER BY v.versao;

C09. Quem mudou nível de acesso, sigilo, tipo ou número do processo, ou excluiu e cancelou documentos?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › processo › Consultar Andamento

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Exibição
     - histórico completo

:Pré-requisito: nada a ativar. Andamentos são gravados sempre.

.. admonition:: Atenção
   :class: attention

   Documento excluído some da árvore, mas o andamento "Exclusão do documento" fica.

.. code-block:: sql

   SELECT at.dth_abertura, un.sigla AS unidade, us.sigla AS usuario, t.nome AS tarefa,
          (SELECT GROUP_CONCAT(CONCAT(aa.nome, '=', aa.valor) SEPARATOR '; ')
             FROM atributo_andamento aa WHERE aa.id_atividade = at.id_atividade) AS detalhes
   FROM protocolo p
   JOIN atividade at ON at.id_protocolo = p.id_protocolo
   JOIN tarefa t ON t.id_tarefa = at.id_tarefa
   JOIN unidade un ON un.id_unidade = at.id_unidade
   LEFT JOIN usuario us ON us.id_usuario = at.id_usuario_origem
   WHERE p.protocolo_formatado = @nup
     AND at.id_tarefa IN (33, 51, 58, 105, 106, 107, 108, 109, 110, 111, 113, 114, 122, 123, 126, 128, 129, 137)
   ORDER BY at.dth_abertura;

Assinatura
----------

C08. Quem assinou os documentos, e de que forma?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › processo › árvore de documentos

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - No documento
     - assinaturas no rodapé
   * - Andamentos
     - "Assinado Documento" e "Cancelamento de assinatura"

:Pré-requisito: nada a ativar. Assinaturas são gravadas sempre.

.. admonition:: Atenção
   :class: attention

   Assinatura cancelada continua na tabela, com valida = N.

.. code-block:: sql

   SELECT pd.protocolo_formatado AS documento, a.nome, a.cpf, un.sigla AS unidade, at.dth_abertura AS data_assinatura,
          CASE a.sta_forma_autenticacao WHEN 'C' THEN 'certificado digital' WHEN 'S' THEN 'senha'
               WHEN 'O' THEN 'login único (SSO)' WHEN 'M' THEN 'módulo' END AS forma, a.sin_ativo AS valida
   FROM protocolo p
   JOIN documento d ON d.id_procedimento = p.id_protocolo
   JOIN protocolo pd ON pd.id_protocolo = d.id_documento
   JOIN assinatura a ON a.id_documento = d.id_documento
   JOIN unidade un ON un.id_unidade = a.id_unidade
   LEFT JOIN atividade at ON at.id_atividade = a.id_atividade
   WHERE p.protocolo_formatado = @nup
   ORDER BY at.dth_abertura;

Sigilo e acesso
---------------

C10. Quem deu, cassou ou renunciou credencial em processo sigiloso?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › processo › Gerenciar Credenciais

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Visão da unidade
     - Acervo de Processos Sigilosos

:Pré-requisito: nada a ativar. Andamentos são gravados sempre.

.. admonition:: Atenção
   :class: attention

   Na consulta, quem_fez é quem executou; o usuário que recebeu a credencial está em detalhes.

.. code-block:: sql

   SELECT at.dth_abertura, un.sigla AS unidade, us.sigla AS quem_fez, t.nome AS tarefa,
          (SELECT GROUP_CONCAT(CONCAT(aa.nome, '=', aa.valor) SEPARATOR '; ')
             FROM atributo_andamento aa WHERE aa.id_atividade = at.id_atividade) AS detalhes
   FROM protocolo p
   JOIN atividade at ON at.id_protocolo = p.id_protocolo
   JOIN tarefa t ON t.id_tarefa = at.id_tarefa
   JOIN unidade un ON un.id_unidade = at.id_unidade
   LEFT JOIN usuario us ON us.id_usuario = at.id_usuario_origem
   WHERE p.protocolo_formatado = @nup
     AND at.id_tarefa IN (61, 66, 67, 68, 69, 71, 72, 77, 78, 79, 80, 117, 118, 119, 120, 121, 127)
   ORDER BY at.dth_abertura;

C11. Quem deu acesso externo ao processo, e o que os usuários externos consultaram?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › processo › Gerenciar Disponibilizações de Acesso Externo

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Consultas externas
     - SEI > Infra > Auditoria, recurso processo_consulta_externa ou documento_consulta_externa
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Acessos e Usuários Externos** ativa (ver :ref:`ativar-regra`). As concessões ficam sempre no andamento. A regra é preciso para as consultas externas.

.. admonition:: Atenção
   :class: attention

   Consulta externa não tem usuário interno; identifique pelo IP e pela operação.

.. code-block:: sql

   SELECT at.dth_abertura, un.sigla AS unidade, us.sigla AS quem_fez, t.nome AS tarefa,
          (SELECT GROUP_CONCAT(CONCAT(aa.nome, '=', aa.valor) SEPARATOR '; ')
             FROM atributo_andamento aa WHERE aa.id_atividade = at.id_atividade) AS detalhes
   FROM protocolo p
   JOIN atividade at ON at.id_protocolo = p.id_protocolo
   JOIN tarefa t ON t.id_tarefa = at.id_tarefa
   JOIN unidade un ON un.id_unidade = at.id_unidade
   LEFT JOIN usuario us ON us.id_usuario = at.id_usuario_origem
   WHERE p.protocolo_formatado = @nup
     AND at.id_tarefa IN (50, 52, 86, 87, 88, 89, 90)
   ORDER BY at.dth_abertura;

   SELECT a.dth_acesso, a.recurso, a.ip, a.user_agent, LEFT(a.operacao, 300) AS operacao
   FROM infra_auditoria a
   WHERE a.recurso IN ('processo_consulta_externa', 'documento_consulta_externa', 'usuario_externo_logar')
     AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

Usuários e sessões
------------------

C12. O que um usuário fez em um período?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Sigla do Usuário
     - <sigla>
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regras **Geral**, **Visualização de Processos**, **Visualização de Documentos** ativas (ver :ref:`ativar-regra`). Andamentos aparecem sempre; ações sem regra ativa só aparecem se geraram andamento.

.. admonition:: Atenção
   :class: attention

   A consulta junta as duas fontes, auditoria e andamentos.

.. code-block:: sql

   SELECT a.dth_acesso AS quando, 'auditoria' AS fonte, a.recurso AS acao, a.sigla_unidade AS unidade, a.ip
   FROM infra_auditoria a
   WHERE a.sigla_usuario = @usuario AND a.dth_acesso BETWEEN @inicio AND @fim
   UNION ALL
   SELECT at.dth_abertura, 'andamento', CONCAT(p.protocolo_formatado, ': ', t.nome), un.sigla, NULL
   FROM atividade at
   JOIN usuario us ON us.id_usuario = at.id_usuario_origem
   JOIN tarefa t ON t.id_tarefa = at.id_tarefa
   JOIN protocolo p ON p.id_protocolo = at.id_protocolo
   JOIN unidade un ON un.id_unidade = at.id_unidade
   WHERE us.sigla = @usuario AND at.dth_abertura BETWEEN @inicio AND @fim
   ORDER BY quando;

C13. O que um administrador fez emulando outro usuário?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: Sem filtro na tela

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Usar
     - a consulta SQL (coluna do emulador)

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Geral** ativa (ver :ref:`ativar-regra`). Vale a regra de cada recurso usado durante a emulação.

.. admonition:: Atenção
   :class: attention

   Consulta conferida só quanto à sintaxe: o banco de conferência não tinha emulação registrada.

.. code-block:: sql

   SELECT a.dth_acesso, a.sigla_usuario_emulador AS administrador, a.sigla_usuario AS usuario_emulado, a.recurso, a.sigla_unidade
   FROM infra_auditoria a
   WHERE a.id_usuario_emulador IS NOT NULL AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

C14. Quando um usuário entrou no SEI, de onde e com qual navegador?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SIP › Acessos

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Sistema
     - SEI
   * - Usuário
     - <sigla>
   * - Período
     - data e hora inicial e final

:Pré-requisito: nada a ativar. Logins são gravados sempre.

.. admonition:: Atenção
   :class: attention

   O SIP apaga logins com mais de 90 dias (parâmetro SIP_TEMPO_DIAS_HISTORICO_ACESSOS). Para guardar mais, aumente o parâmetro antes de precisar.

.. code-block:: sql

   SELECT l.dth_login, s.sigla AS sistema, u.sigla AS usuario, ue.sigla AS emulador,
          l.remote_addr, l.http_x_forwarded_for, l.user_agent, l.id_login_sso IS NOT NULL AS login_sso
   FROM sip.login l
   JOIN sip.usuario u ON u.id_usuario = l.id_usuario
   JOIN sip.sistema s ON s.id_sistema = l.id_sistema
   LEFT JOIN sip.usuario ue ON ue.id_usuario = l.id_usuario_emulador
   WHERE u.sigla = @usuario AND l.dth_login BETWEEN @inicio AND @fim
   ORDER BY l.dth_login;

Administração
-------------

C15. Quem concedeu ou retirou permissões e perfis?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SIP › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Recurso
     - ``permissao_cadastrar, permissao_alterar ou permissao_excluir``
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Geral (do sistema SIP)** ativa (ver :ref:`ativar-regra`).

.. admonition:: Atenção
   :class: attention

   A atribuição de permissões em bloco aparece como uma linha permissao_cadastrar por permissão.

.. code-block:: sql

   SELECT a.dth_acesso, a.sigla_usuario AS quem_fez, a.recurso, a.ip, LEFT(a.operacao, 400) AS operacao
   FROM sip.infra_auditoria a
   WHERE (a.recurso LIKE 'permissao\_%' OR a.recurso LIKE 'perfil\_%' OR a.recurso LIKE 'rel\_perfil\_%'
          OR a.recurso LIKE 'coordenador\_%' OR a.recurso LIKE 'administrador\_%')
     AND a.recurso NOT LIKE '%\_listar' AND a.recurso NOT LIKE '%\_consultar' AND a.recurso NOT LIKE '%\_selecionar'
     AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

C16. Quem alterou tipos de processo, tipos de documento, unidades ou modelos?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SEI › Infra › Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Recurso
     - ``o do cadastro, por exemplo tipo_procedimento_alterar``
   * - Período
     - data e hora inicial e final

.. admonition:: Resultado pode ser grande
   :class: warning

   Restrinja o período e preencha o maior número de campos antes de pesquisar; a própria tela pede isso.

:Pré-requisito: regra **Geral** ativa (ver :ref:`ativar-regra`).

.. admonition:: Atenção
   :class: attention

   Parâmetros do sistema não são auditados.

.. code-block:: sql

   SELECT a.dth_acesso, a.sigla_usuario, a.recurso, LEFT(a.operacao, 400) AS operacao
   FROM infra_auditoria a
   WHERE (a.recurso LIKE '%\_cadastrar' OR a.recurso LIKE '%\_alterar' OR a.recurso LIKE '%\_excluir'
          OR a.recurso LIKE '%\_desativar' OR a.recurso LIKE '%\_reativar')
     AND a.recurso NOT LIKE 'procedimento\_%' AND a.recurso NOT LIKE 'documento\_%'
     AND a.dth_acesso BETWEEN @inicio AND @fim
   ORDER BY a.dth_acesso;

C17. Quais regras de auditoria estão ativas?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:Tela: SIP › Regras de Auditoria

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Campo
     - Valor
   * - Órgão do Sistema e Sistema
     - SEI ou SIP

:Pré-requisito: nada a ativar.

.. admonition:: Atenção
   :class: attention

   Regra inativa não grava nada, mesmo com recursos marcados.

.. code-block:: sql

   SELECT r.descricao, r.sin_ativo, COUNT(rr.recurso) AS recursos
   FROM infra_regra_auditoria r
   LEFT JOIN infra_regra_auditoria_recurso rr ON rr.id_infra_regra_auditoria = r.id_infra_regra_auditoria
   GROUP BY r.descricao, r.sin_ativo
   ORDER BY r.descricao;


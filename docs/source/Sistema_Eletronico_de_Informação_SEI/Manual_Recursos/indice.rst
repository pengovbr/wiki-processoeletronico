Índice dos recursos
===================

Recursos do core, sem módulos, por tipo de operação. 

| - **Descrição**: o que a operação faz e, abaixo, a tela e o menu em que aparece; nos poucos recursos sem uso no código do core, a descrição vem do nome. 
| - **Grava**: o código chama a auditoria para o recurso. 
| - **Regra nativa**: regra da instalação que já o inclui. Só aparece em Infra › Auditoria o recurso que grava e está em regra ativa (ver :ref:`ativar-regra`). 
|
.. raw:: html

   <style>
   /* Cores e fontes do próprio Furo: o filtro acompanha o tema claro e o escuro da wiki. */
   .mr-filtro { display: grid; grid-template-columns: repeat(auto-fit, minmax(11rem, 1fr)); gap: .75rem 1rem;
     padding: 1rem; margin: 1rem 0 1.5rem; border: 1px solid var(--color-background-border);
     border-radius: .25rem; background: var(--color-background-secondary); }
   .mr-filtro label { display: flex; flex-direction: column; gap: .25rem; font-size: .85rem; font-weight: 600;
     color: var(--color-foreground-primary); }
   .mr-filtro input[type=search], .mr-filtro select { font: inherit; font-weight: 400; padding: .4rem .5rem;
     color: var(--color-foreground-primary); background: var(--color-background-primary);
     border: 1px solid var(--color-background-border); border-radius: .2rem; }
   .mr-filtro label.mr-check { flex-direction: row; align-items: center; font-weight: 400; }
   .mr-filtro .mr-total { grid-column: 1 / -1; margin: 0; font-size: .85rem; color: var(--color-foreground-muted); }
   table.recursos-tabela td p { margin: 0; }
   table.recursos-tabela td p + p { margin-top: .25rem; font-size: .85em; color: var(--color-foreground-muted); }
   table.recursos-tabela { font-size: .9em; }
   table.recursos-tabela td:nth-child(2) code { white-space: normal; }
   table.recursos-tabela { width: 100%; }
   table.recursos-tabela td:nth-child(3) { min-width: 15rem; }
   </style>
   <form class="mr-filtro" id="mr-filtro" role="search" onsubmit="return false">
     <label>Buscar<input type="search" id="mr-busca" placeholder="Recurso, descrição, tela ou menu"></label>
     <label>Operação<select id="mr-op"><option value="">Todas</option></select></label>
     <label>Área<select id="mr-area"><option value="">Todas</option></select></label>
     <label>Sistema<select id="mr-sis"><option value="">SEI e SIP</option><option>SEI</option><option>SIP</option></select></label>
     <label class="mr-check"><input type="checkbox" id="mr-grava"> Só os que gravam auditoria</label>
     <p class="mr-total" id="mr-total" aria-live="polite"></p>
   </form>
   <script>
   document.addEventListener('DOMContentLoaded', function () {
     var sem = function (s) { return s.normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase(); };
     var tabelas = Array.prototype.slice.call(document.querySelectorAll('table.recursos-tabela'));
     var linhas = [], areas = {};
     tabelas.forEach(function (t) {
       var secao = t.closest('section');
       var op = secao.querySelector('h2').firstChild.textContent.trim();
       document.getElementById('mr-op').insertAdjacentHTML('beforeend', '<option></option>');
       document.getElementById('mr-op').lastChild.textContent = op;
       t.querySelectorAll('tbody tr').forEach(function (tr) {
         var c = tr.children;
         // Quebra de linha do nome do recurso só depois de cada sublinhado.
         c[1].querySelectorAll('span.pre').forEach(function (s) { s.innerHTML = s.textContent.replace(/_/g, '_<wbr>'); });
         var area = c[3].textContent.trim();
         areas[area] = 1;
         linhas.push({ tr: tr, secao: secao, op: op, sis: c[0].textContent.trim(), area: area,
                       grava: c[4].textContent.trim() === 'sim', texto: sem(tr.textContent) });
       });
     });
     Object.keys(areas).sort(function (a, b) { return a.localeCompare(b, 'pt'); }).forEach(function (a) {
       var o = document.createElement('option'); o.textContent = a; document.getElementById('mr-area').appendChild(o);
     });
     var el = function (id) { return document.getElementById(id); };
     function filtrar() {
       var termos = sem(el('mr-busca').value).split(/\s+/).filter(Boolean);
       var op = el('mr-op').value, area = el('mr-area').value, sis = el('mr-sis').value, grava = el('mr-grava').checked;
       var n = 0, visiveis = new Map();
       linhas.forEach(function (l) {
         var ok = (!op || l.op === op) && (!area || l.area === area) && (!sis || l.sis === sis) && (!grava || l.grava) &&
                  termos.every(function (t) { return l.texto.indexOf(t) >= 0; });
         l.tr.hidden = !ok;
         if (ok) { n++; visiveis.set(l.secao, 1); }
       });
       tabelas.forEach(function (t) { var s = t.closest('section'); s.hidden = !visiveis.has(s); });
       el('mr-total').textContent = n + ' de ' + linhas.length + ' recursos';
     }
     ['mr-busca', 'mr-op', 'mr-area', 'mr-sis', 'mr-grava'].forEach(function (id) {
       el(id).addEventListener(id === 'mr-busca' ? 'input' : 'change', filtrar);
     });
     // A busca da wiki abre a página com ?highlight=termo: o filtro já vem preenchido com ele.
     var termo = new URLSearchParams(location.search).get('highlight');
     if (termo) el('mr-busca').value = termo;
     filtrar();
   });
   </script>

Consultar e listar
------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``acesso_externo_consultar``
     - Lê um acesso externo a processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - 
   * - SEI
     - ``acesso_externo_gerenciar``
     - Abre a lista de acessos externos concedidos no processo.

       *Tela: Gerenciar Disponibilizações de Acesso Externo.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``acesso_externo_listar``
     - Lista os acessos externos a processos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - 
   * - SEI
     - ``acesso_externo_protocolo_detalhe``
     - Mostra quais protocolos foram liberados num acesso externo.

       *Tela: Protocolos Disponibilizados para Acesso Externo.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``acesso_externo_protocolo_selecionar``
     - Abre a janela de seleção (lupa) de protocolos liberados em acessos externos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``assinatura_externa_gerenciar``
     - Abre as liberações de assinatura externa de um documento.

       *Tela: Gerenciar Assinaturas Externas.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``documento_consulta_externa``
     - Usuário externo consulta documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``processo_consulta_externa``
     - Usuário externo consulta processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``termo_uso_consultar``
     - Lê um termo de uso do usuário externo, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Termo de Uso.*
     - Acesso externo e usuário externo
     - sim
     - 
   * - SEI
     - ``termo_uso_listar``
     - Lista os termos de uso do usuário externo.

       *Tela: Termos de Uso. Menu: Administração › Usuários Externos › Termos de Uso.*
     - Acesso externo e usuário externo
     - sim
     - 
   * - SEI
     - ``usuario_externo_consultar``
     - Lê um usuário externo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``usuario_externo_listar``
     - Lista os usuários externos.

       *Tela: Usuários Externos. Menu: Administração › Usuários Externos › Listar.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``usuario_validar_acesso``
     - Pede de novo a senha do usuário antes de abrir processo sigiloso (tela Identificação de Acesso).

       *Tela: Identificação de Acesso.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``acompanhamento_consultar``
     - Lê um acompanhamento especial, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``acompanhamento_gerenciar``
     - Abre os acompanhamentos especiais de um processo.

       *Tela: Acompanhamentos Especiais do Processo.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``acompanhamento_listar``
     - Lista os acompanhamentos especiais.

       *Tela: Acompanhamento Especial. Menu: Acompanhamento Especial.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``acompanhamento_selecionar``
     - Abre a janela de seleção (lupa) de acompanhamentos especiais, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``andamento_instalacao_consultar``
     - Lê um andamento de instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_instalacao_listar``
     - Lista os andamentos de instalação do SEI Federação.

       *Tela: Histórico da Instalação.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_marcador_consultar``
     - Lê um marcador aplicado a processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_marcador_gerenciar``
     - Abre os marcadores aplicados a um processo.

       *Tela: Marcadores do Processo.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``andamento_marcador_listar``
     - Lista os marcadores aplicados a processos.

       *Tela: Histórico de Marcadores do Processo.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_plano_trabalho_consultar``
     - Lê um andamento de plano de trabalho, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_plano_trabalho_listar``
     - Lista os andamentos de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``anotacao_consultar``
     - Lê uma anotação de processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``anotacao_listar``
     - Lista as anotações de processos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``atividade_consultar``
     - Lê um andamento de processo (atividade na unidade), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``atividade_listar``
     - Lista os andamentos de processos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``atividade_unidade_detalhe``
     - Detalha as atividades de uma unidade no relatório de atividades.

       *Tela: Detalhe de Atividades.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``atividade_unidade_pesquisar``
     - Gera o relatório de atividades da unidade num período.

       *Tela: Relatório de Atividade na Unidade. Menu: Relatórios › Atividade na Unidade.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``comentario_consultar``
     - Lê um comentário de processo, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Comentário.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``comentario_listar``
     - Lista os comentários de processos.

       *Tela: Comentários.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``controle_prazo_consultar``
     - Lê um controle de prazo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``controle_prazo_listar``
     - Lista os controles de prazo.

       *Tela: Controles de Prazos. Menu: Controle de Prazos.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``controle_unidade_detalhar``
     - Detalha os processos por ponto de controle da unidade.

       *Tela: Controle da Unidade.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``controle_unidade_gerar_grafico``
     - Gera o gráfico de pontos de controle da unidade.

       *Tela: Pontos de Controle.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``controle_unidade_listar``
     - Lista os registros de controle de processos da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``etapa_trabalho_consultar``
     - Lê uma etapa de plano de trabalho, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Etapa de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``etapa_trabalho_listar``
     - Lista as etapas de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``etapa_trabalho_selecionar``
     - Abre a janela de seleção (lupa) de etapas de plano de trabalho, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``grupo_acompanhamento_consultar``
     - Lê um grupo de acompanhamento especial, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``grupo_acompanhamento_listar``
     - Lista os grupos de acompanhamento especial.

       *Tela: Grupos de Acompanhamento.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``item_etapa_consultar``
     - Lê um item de etapa de plano de trabalho, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Item da Etapa.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``item_etapa_consultar_andamento``
     - Consulta o andamento de um item de etapa do plano de trabalho.

       *Tela: Consultar Item da Etapa.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``item_etapa_listar``
     - Lista os itens de etapa de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``item_etapa_selecionar``
     - Abre a janela de seleção (lupa) de itens de etapa de plano de trabalho, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``marcador_consultar``
     - Lê um marcador, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Marcador.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``marcador_listar``
     - Lista os marcadores.

       *Tela: Marcadores. Menu: Marcadores.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``marcador_selecionar``
     - Abre a janela de seleção (lupa) de marcadores, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``plano_trabalho_consultar``
     - Lê um plano de trabalho, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``plano_trabalho_consultar_historico``
     - Mostra o histórico do plano de trabalho de um processo.

       *Tela: Histórico do Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``plano_trabalho_detalhar``
     - Mostra o plano de trabalho de um processo.

       *Tela: Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``plano_trabalho_listar``
     - Lista os planos de trabalho.

       *Tela: Planos de Trabalho. Menu: Administração › Planos de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``plano_trabalho_selecionar``
     - Abre a janela de seleção (lupa) de planos de trabalho, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``reabertura_programada_consultar``
     - Lê uma reabertura programada, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``reabertura_programada_gerenciar``
     - Abre as reaberturas programadas do processo.

       *Tela: Reaberturas Programadas do Processo.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``reabertura_programada_listar``
     - Lista as reaberturas programadas.

       *Tela: Reaberturas Programadas. Menu: Reabertura Programada.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``retorno_programado_consultar``
     - Lê um retorno programado, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Retorno Programado.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``retorno_programado_listar``
     - Lista os retornos programados.

       *Tela: Retorno Programado. Menu: Retorno Programado.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``assinante_consultar``
     - Lê uma assinatura de unidade (cargo e função para assinar), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Assinatura da Unidade.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``assinante_listar``
     - Lista as assinaturas de unidade.

       *Tela: Assinaturas das Unidades. Menu: Administração › Assinaturas das Unidades.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``assinante_selecionar``
     - Abre a janela de seleção (lupa) de assinaturas de unidade, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - não
     - 
   * - SEI
     - ``assinatura_avancada_ajuda``
     - Pelo nome: mostra a ajuda da assinatura eletrônica avançada.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Assinatura
     - não
     - 
   * - SEI
     - ``assinatura_consultar``
     - Lê uma assinatura de documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``assinatura_digital_ajuda``
     - Mostra a ajuda da assinatura com certificado digital.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - não
     - 
   * - SEI
     - ``assinatura_listar``
     - Lista as assinaturas de documentos.

       *Tela: Assinaturas.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``assinatura_verificar``
     - Consulta as assinaturas de um documento.

       *Tela: Consulta de Assinaturas.*
     - Assinatura
     - não
     - Geral
   * - SEI
     - ``cargo_consultar``
     - Lê um cargo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``cargo_listar``
     - Lista os cargos.

       *Tela: Cargos. Menu: Contatos › Cargos › Listar.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``cargo_selecionar``
     - Abre a janela de seleção (lupa) de cargos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - não
     - 
   * - SEI
     - ``tarja_assinatura_consultar``
     - Lê uma tarja de assinatura, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Tarja.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``tarja_assinatura_listar``
     - Lista as tarjas de assinatura.

       *Tela: Tarjas. Menu: Administração › Editor › Tarjas.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``tarja_assinatura_montar``
     - Monta a tarja de assinatura exibida no documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - não
     - 
   * - SEI
     - ``auditoria_protocolo_consultar``
     - Lê um registro temporário de visualização de protocolo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SEI
     - ``auditoria_protocolo_listar``
     - Lista os registros temporários de visualização de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SIP
     - ``infra_auditoria_listar``
     - Consultar a auditoria do SIP (Infra > Auditoria).

       *Tela: Auditoria. Menu: Infra › Auditoria.*
     - Auditoria
     - não
     - Geral
   * - SIP
     - ``infra_regra_auditoria_consultar``
     - Lê uma regra de auditoria replicada do SIP, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``infra_regra_auditoria_listar``
     - Lista as regras de auditoria replicadas do SIP.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``infra_regra_auditoria_recurso_listar``
     - Lista os recursos de regras de auditoria replicadas.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``regra_auditoria_consultar``
     - Lê uma regra de auditoria, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SIP
     - ``regra_auditoria_listar``
     - Listar regras de auditoria.

       *Sem tela própria: conferido dentro de outras operações. Menu: Regras de Auditoria.*
     - Auditoria
     - sim
     - 
   * - SIP
     - ``rel_regra_auditoria_recurso_consultar``
     - Lê um recurso de regra de auditoria, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SIP
     - ``rel_regra_auditoria_recurso_listar``
     - Lista os recursos de regras de auditoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SEI
     - ``base_conhecimento_consultar``
     - Lê um procedimento da base de conhecimento, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Procedimento.*
     - Base de conhecimento
     - sim
     - 
   * - SEI
     - ``base_conhecimento_listar``
     - Lista os procedimentos da base de conhecimento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - sim
     - 
   * - SEI
     - ``base_conhecimento_listar_associadas``
     - Lista as bases de conhecimento associadas ao tipo de processo.

       *Tela: Bases de Conhecimento Associadas.*
     - Base de conhecimento
     - não
     - 
   * - SEI
     - ``base_conhecimento_pesquisar``
     - Pesquisa a base de conhecimento.

       *Tela: Base de Conhecimento. Menu: Base de Conhecimento.*
     - Base de conhecimento
     - não
     - 
   * - SEI
     - ``base_conhecimento_selecionar``
     - Abre a janela de seleção (lupa) de procedimentos da base de conhecimento, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - não
     - 
   * - SEI
     - ``base_conhecimento_versoes``
     - Lista as versões de um procedimento da base de conhecimento.

       *Tela: Versões do Procedimento.*
     - Base de conhecimento
     - não
     - 
   * - SEI
     - ``bloco_assinatura_listar``
     - Lista os blocos de assinatura.

       *Tela: Blocos de Assinatura. Menu: Assinatura.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_consultar``
     - Lê um bloco, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Bloco.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_interno_listar``
     - Lista os blocos internos.

       *Tela: Blocos Internos. Menu: Internos.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_interno_listar_disponibilizados``
     - Lista os blocos internos disponibilizados para a unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_listar``
     - Lista os blocos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_navegar``
     - Navega entre os documentos de um bloco.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_reuniao_listar``
     - Lista os blocos de reunião.

       *Tela: Blocos de Reunião. Menu: Reunião.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_reuniao_listar_disponibilizados``
     - Lista os blocos de reunião disponibilizados para a unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_selecionar_documento``
     - Abre a seleção de bloco para incluir um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_selecionar_processo``
     - Abre a seleção de bloco para incluir um processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``grupo_bloco_consultar``
     - Lê um grupo de blocos, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Grupo de Bloco.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``grupo_bloco_listar``
     - Lista os grupos de blocos.

       *Tela: Grupos de Blocos.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_protocolo_consultar``
     - Lê um protocolo incluído em bloco, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Rel_Bloco_Protocolo.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_protocolo_listar``
     - Lista os protocolos incluídos em blocos.

       *Tela: Documentos em Bloco.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_unidade_consultar``
     - Lê um vínculo entre bloco e unidade (disponibilização), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_unidade_listar``
     - Lista os vínculos entre blocos e unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_bloco_listar``
     - Lista os usuários em grupos de blocos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_bloco_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de usuários em grupos de blocos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Bloco
     - não
     - 
   * - SEI
     - ``cidade_consultar``
     - Lê uma cidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``cidade_listar``
     - Lista as cidades.

       *Tela: Cidades. Menu: Administração › Países, Estados e Cidades › Cidades › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``cidade_selecionar``
     - Abre a janela de seleção (lupa) de cidades, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_consultar``
     - Lê um contato, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``contato_gerar_relatorios``
     - Gera relatórios de contatos.

       *Tela: Relatórios de Contatos.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_listar``
     - Lista os contatos.

       *Tela: Contatos. Menu: Contatos › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``contato_relatorio_temporarios``
     - Lista os contatos temporários para validação.

       *Tela: Relatório de Contatos Temporários. Menu: Relatórios › Contatos Temporários.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_selecionar``
     - Abre a janela de seleção (lupa) de contatos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``grupo_contato_consultar``
     - Lê um grupo de contatos da unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``grupo_contato_institucional_consultar``
     - Lê um grupo de contatos institucional, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``grupo_contato_institucional_listar``
     - Lista os grupos de contatos institucionais.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Contatos › Listar.*
     - Contato
     - não
     - 
   * - SEI
     - ``grupo_contato_institucional_selecionar``
     - Abre a janela de seleção (lupa) de grupos de contatos institucionais, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``grupo_contato_listar``
     - Lista os grupos de contatos da unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: Grupos › Contatos.*
     - Contato
     - sim
     - 
   * - SEI
     - ``grupo_contato_selecionar``
     - Abre a janela de seleção (lupa) de grupos de contatos da unidade, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``pais_consultar``
     - Lê um país, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar País.*
     - Contato
     - sim
     - 
   * - SEI
     - ``pais_listar``
     - Lista os países.

       *Tela: Países. Menu: Administração › Países, Estados e Cidades › Países › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``pais_selecionar``
     - Abre a janela de seleção (lupa) de países, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``tipo_contato_consultar``
     - Lê um tipo de contato, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tipo_contato_listar``
     - Lista os tipos de contato.

       *Tela: Tipos de Contato. Menu: Contatos › Tipos › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tipo_contato_selecionar``
     - Abre a janela de seleção (lupa) de tipos de contato, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``titulo_consultar``
     - Lê um título (de contato), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Título.*
     - Contato
     - sim
     - 
   * - SEI
     - ``titulo_listar``
     - Lista os títulos (de contato).

       *Tela: Títulos. Menu: Contatos › Títulos › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``titulo_selecionar``
     - Abre a janela de seleção (lupa) de títulos (de contato), para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``tratamento_consultar``
     - Lê um tratamento (forma de tratamento do contato), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tratamento_listar``
     - Lista os tratamentos.

       *Tela: Tratamentos. Menu: Contatos › Tratamentos › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tratamento_selecionar``
     - Abre a janela de seleção (lupa) de tratamentos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``uf_consultar``
     - Lê um estado (UF), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``uf_listar``
     - Lista os estados (UF).

       *Tela: Estados. Menu: Administração › Países, Estados e Cidades › Estados › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``uf_selecionar``
     - Abre a janela de seleção (lupa) de estados (UF), para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``vocativo_consultar``
     - Lê um vocativo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - 
   * - SEI
     - ``vocativo_listar``
     - Lista os vocativos.

       *Tela: Vocativos. Menu: Contatos › Vocativos › Listar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``vocativo_selecionar``
     - Abre a janela de seleção (lupa) de vocativos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``acesso_consultar``
     - Lê um registro de acesso a protocolo restrito ou sigiloso (credencial ou controle interno), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``acesso_federacao_consultar``
     - Lê um acesso concedido pelo SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Tela: SEI Federação.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``acesso_federacao_gerenciar``
     - Abre a lista de envios do processo pelo SEI Federação.

       *Tela: SEI Federação.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``acesso_federacao_listar``
     - Lista os acessos concedidos pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``acesso_listar``
     - Lista os registros de acesso.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``credencial_assinatura_gerenciar``
     - Abre as credenciais de assinatura de um documento sigiloso.

       *Tela: Gerenciar Credenciais de Assinatura.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``hipotese_legal_consultar``
     - Lê uma hipótese legal de restrição de acesso, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Hipótese Legal.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``hipotese_legal_listar``
     - Lista as hipóteses legais de restrição de acesso.

       *Tela: Hipóteses Legais. Menu: Administração › Hipóteses Legais › Listar.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``hipotese_legal_selecionar``
     - Abre a janela de seleção (lupa) de hipóteses legais de restrição de acesso, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``nivel_acesso_permitido_consultar``
     - Lê um nível de acesso permitido para tipo de processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``nivel_acesso_permitido_listar``
     - Lista os níveis de acesso permitidos para tipos de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``procedimento_credencial_gerenciar``
     - Gerenciar credenciais de processo sigiloso.

       *Tela: Gerenciar Credenciais.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``procedimento_credencial_listar``
     - Lista os processos sigilosos com credencial na unidade.

       *Tela: Processos com Credencial na Unidade.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``anexo_consultar``
     - Lê um arquivo anexo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``anexo_listar``
     - Lista os arquivos anexos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_consultar``
     - Lê um documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_consultar_recebido``
     - Consulta os dados de registro de um documento externo.

       *Tela: Consultar Registro de Documento Externo.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_geracao_consultar``
     - Lê um registro de geração de documento (modelo ou texto padrão usado), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_geracao_listar``
     - Lista os registros de geração de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_gerado_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de documentos internos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_listar``
     - Lista os documentos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_modelo_selecionar``
     - Abre a janela de seleção (lupa) de documentos usados como modelo, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_recebido_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de documentos externos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_selecionar``
     - Abre a janela de seleção (lupa) de documentos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_versao_comparar``
     - Compara duas versões do texto de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_versao_listar``
     - Lista as versões de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``editor_montar``
     - Abre o editor de texto de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``editor_simular``
     - Mostra a prévia do documento no editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``estilo_consultar``
     - Lê um estilo de formatação do editor, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Estilo.*
     - Documento
     - sim
     - 
   * - SEI
     - ``estilo_listar``
     - Lista os estilos de formatação do editor.

       *Tela: Estilos. Menu: Administração › Editor › Estilos.*
     - Documento
     - sim
     - 
   * - SEI
     - ``estilo_selecionar``
     - Abre a janela de seleção (lupa) de estilos de formatação do editor, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``formulario_consultar``
     - Lê um formulário preenchido, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``modelo_consultar``
     - Lê um modelo de documento (editor), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Modelo.*
     - Documento
     - sim
     - 
   * - SEI
     - ``modelo_listar``
     - Lista os modelos de documento.

       *Tela: Modelos. Menu: Administração › Editor › Modelos › Listar.*
     - Documento
     - sim
     - 
   * - SEI
     - ``modelo_selecionar``
     - Abre a janela de seleção (lupa) de modelos de documento, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``novidade_consultar``
     - Lê uma novidade (aviso de versão exibido aos usuários), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Novidade.*
     - Documento
     - sim
     - 
   * - SEI
     - ``novidade_listar``
     - Lista as novidades.

       *Tela: Novidades. Menu: Administração › Novidades.*
     - Documento
     - sim
     - 
   * - SEI
     - ``novidade_mostrar``
     - Mostra as novidades liberadas aos usuários.

       *Tela: Novidades.*
     - Documento
     - não
     - 
   * - SEI
     - ``numeracao_consultar``
     - Lê uma numeração de documentos, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``numeracao_listar``
     - Lista as numerações de documentos.

       *Tela: Numerações. Menu: Administração › Tipos de Documento › Numeração.*
     - Documento
     - sim
     - 
   * - SEI
     - ``protocolo_modelo_consultar``
     - Lê um favorito (protocolo marcado como modelo), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Favorito.*
     - Documento
     - sim
     - 
   * - SEI
     - ``protocolo_modelo_gerenciar``
     - Inclui ou retira um protocolo dos favoritos.

       *Tela: Favoritos.*
     - Documento
     - não
     - 
   * - SEI
     - ``protocolo_modelo_listar``
     - Lista os favoritos.

       *Tela: Favoritos. Menu: Favoritos.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_documento_consultar``
     - Lê uma seção do texto de um documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_documento_listar``
     - Lista as seções do texto dos documentos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_modelo_consultar``
     - Lê uma seção de modelo de documento, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Seção.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_modelo_listar``
     - Lista as seções de modelo de documento.

       *Tela: Seções.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_modelo_selecionar``
     - Abre a janela de seleção (lupa) de seções de modelo de documento, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``serie_consultar``
     - Lê um tipo de documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_escolha_consultar``
     - Lê um tipo de documento escolhido pela unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_escolha_listar``
     - Lista os tipos de documento escolhidos pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_listar``
     - Lista os tipos de documento.

       *Tela: Tipos de Documento. Menu: Administração › Tipos de Documento › Listar.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_publicacao_consultar``
     - Lê um tipo de documento publicável no órgão, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_publicacao_listar``
     - Lista os tipos de documento publicáveis no órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_restricao_consultar``
     - Lê uma restrição de tipo de documento por órgão ou unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_restricao_listar``
     - Lista as restrições de tipo de documento por órgão ou unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_selecionar``
     - Abre a janela de seleção (lupa) de tipos de documento, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``serie_selecionar_acesso_externo``
     - Abre a seleção de tipos de documento que o usuário externo pode peticionar.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``texto_padrao_interno_consultar``
     - Lê um texto padrão da unidade, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Texto Padrão Interno.*
     - Documento
     - sim
     - 
   * - SEI
     - ``texto_padrao_interno_listar``
     - Lista os textos padrão da unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: Textos Padrão.*
     - Documento
     - sim
     - 
   * - SEI
     - ``texto_padrao_interno_selecionar``
     - Abre a janela de seleção (lupa) de textos padrão da unidade, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``tipo_conferencia_consultar``
     - Lê um tipo de conferência de documento digitalizado, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Tipo de Conferência.*
     - Documento
     - sim
     - 
   * - SEI
     - ``tipo_conferencia_listar``
     - Lista os tipos de conferência de documento digitalizado.

       *Tela: Tipos de Conferência. Menu: Administração › Tipos de Conferência › Listar.*
     - Documento
     - sim
     - 
   * - SEI
     - ``tipo_formulario_consultar``
     - Lê um tipo de formulário, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Tipo de Formulário.*
     - Documento
     - sim
     - 
   * - SEI
     - ``tipo_formulario_listar``
     - Lista os tipos de formulário.

       *Tela: Tipos de Formulários. Menu: Administração › Tipos de Formulários › Listar.*
     - Documento
     - sim
     - 
   * - SEI
     - ``versao_secao_documento_consultar``
     - Lê uma versão de seção de documento (o texto salvo a cada edição), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``versao_secao_documento_listar``
     - Lista as versões de seção de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``email_utilizado_consultar``
     - Lê um e-mail já usado pela unidade (sugestão no envio), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - sim
     - 
   * - SEI
     - ``email_utilizado_listar``
     - Lista os e-mails já usados pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - sim
     - 
   * - SEI
     - ``acao_federacao_consultar``
     - Lê uma ação do SEI Federação (pedido trocado entre instalações), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``acao_federacao_listar``
     - Lista as ações do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``andamentos_consulta_federacao``
     - Consulta os andamentos de um processo em outra instalação do SEI Federação.

       *Tela: Consulta de Andamentos de Processo do SEI Federação.*
     - Federação
     - não
     - 
   * - SEI
     - ``documento_consulta_federacao``
     - Consulta documento de outra instalação do SEI Federação.

       *Tela: Consulta de Documento do SEI Federação.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``grupo_federacao_consultar``
     - Lê um grupo de órgãos do SEI Federação da unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``grupo_federacao_institucional_consultar``
     - Lê um grupo de órgãos do SEI Federação institucional, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - não
     - 
   * - SEI
     - ``grupo_federacao_institucional_listar``
     - Lista os grupos de órgãos do SEI Federação institucionais.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Federação › Listar.*
     - Federação
     - não
     - 
   * - SEI
     - ``grupo_federacao_institucional_selecionar``
     - Abre a janela de seleção (lupa) de grupos de órgãos do SEI Federação institucionais, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - não
     - 
   * - SEI
     - ``grupo_federacao_listar``
     - Lista os grupos de órgãos do SEI Federação da unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: Grupos › Federação.*
     - Federação
     - sim
     - 
   * - SEI
     - ``grupo_federacao_selecionar``
     - Abre a janela de seleção (lupa) de grupos de órgãos do SEI Federação da unidade, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - não
     - 
   * - SEI
     - ``instalacao_federacao_consultar``
     - Lê uma instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``instalacao_federacao_listar``
     - Lista as instalações do SEI Federação.

       *Tela: Instalações do SEI Federação. Menu: Administração › Federação › Instalações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``instalacao_federacao_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de instalações do SEI Federação, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Federação
     - não
     - 
   * - SEI
     - ``instalacao_federacao_verificar_conexao``
     - Testa a conexão com outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``orgao_federacao_consultar``
     - Lê um órgão de outra instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``orgao_federacao_listar``
     - Lista os órgãos de outras instalações do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``orgao_federacao_selecionar``
     - Abre a janela de seleção (lupa) de órgãos de outras instalações do SEI Federação, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - não
     - 
   * - SEI
     - ``processo_consulta_federacao``
     - Consulta processo de outra instalação do SEI Federação.

       *Tela: Consulta de Processo do SEI Federação.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``protocolo_federacao_consultar``
     - Lê um protocolo compartilhado pelo SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``protocolo_federacao_listar``
     - Lista os protocolos compartilhados pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``protocolo_federacao_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de protocolos compartilhados pelo SEI Federação, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Federação
     - não
     - 
   * - SEI
     - ``sinalizacao_federacao_consultar``
     - Lê uma sinalização de processo recebido pelo SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``sinalizacao_federacao_listar``
     - Lista as sinalizações de processos recebidos pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_consultar``
     - Lê uma unidade de outra instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_listar``
     - Lista as unidades de outras instalações do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de unidades de outras instalações do SEI Federação, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Federação
     - não
     - 
   * - SEI
     - ``usuario_federacao_consultar``
     - Lê um usuário de outra instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_listar``
     - Lista os usuários de outras instalações do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de usuários de outras instalações do SEI Federação, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Federação
     - não
     - 
   * - SEI
     - ``arquivamento_consultar``
     - Lê um arquivamento de documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_desarquivamento_listar``
     - Lista os desarquivamentos de documentos.

       *Tela: Desarquivamento. Menu: Desarquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_eliminacao_listar``
     - Lista os documentos arquivados aptos a eliminação.

       *Tela: Documentos para Eliminação. Menu: Documentos para Eliminação.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``arquivamento_listar``
     - Lista os arquivamentos de documentos.

       *Tela: Arquivamento. Menu: Arquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_pesquisar``
     - Pesquisa documentos físicos para arquivamento.

       *Tela: Consultar para Arquivamento.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``arquivo_extensao_consultar``
     - Lê uma extensão de arquivo permitida, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Extensão de Arquivo.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivo_extensao_listar``
     - Lista as extensões de arquivo permitidas.

       *Tela: Extensões de Arquivos Permitidas. Menu: Administração › Extensões de Arquivos Permitidas › Listar.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``avaliacao_documental_consultar``
     - Lê uma avaliação documental, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``avaliacao_documental_listar``
     - Lista as avaliações documentais.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``avaliacao_documental_pesquisar``
     - Pesquisa processos para avaliação documental.

       *Tela: Avaliação Documental. Menu: Avaliação Documental › Avaliação.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``avaliacao_documental_selecionar``
     - Abre a janela de seleção (lupa) de avaliações documentais, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``cpad_composicao_consultar``
     - Pelo nome: lê um membro da CPAD, para mostrar na tela ou para uso de outra operação.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``edital_eliminacao_arquivados_listar``
     - Lista os documentos arquivados de processos em editais de eliminação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``edital_eliminacao_consultar``
     - Lê um edital de eliminação, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Edital de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_conteudo_consultar``
     - Lê um processo incluído em edital de eliminação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_conteudo_listar``
     - Lista os processos incluídos em editais de eliminação.

       *Tela: Processos do Edital de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_erro_consultar``
     - Lê um erro na eliminação de processo do edital, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_erro_listar``
     - Lista os erros na eliminação de processos do edital.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_listar``
     - Lista os editais de eliminação.

       *Tela: Editais de Eliminação. Menu: Editais de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``lixeira_consultar``
     - Lê um documento na lixeira (excluído, ainda recuperável), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``lixeira_listar``
     - Lista os documentos na lixeira.

       *Tela: Lixeira. Menu: Lixeira.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``lixeira_selecionar``
     - Abre a janela de seleção (lupa) de documentos na lixeira, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``localizador_consultar``
     - Lê um localizador (caixa ou pasta de arquivo), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``localizador_listar``
     - Lista os localizadores.

       *Tela: Localizadores. Menu: Localizadores › Listar.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``localizador_protocolos_listar``
     - Lista os documentos do localizador.

       *Tela: Documentos do Localizador.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``localizador_selecionar``
     - Abre a janela de seleção (lupa) de localizadores, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``lugar_localizador_consultar``
     - Lê um lugar de localizador, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``lugar_localizador_listar``
     - Lista os lugares de localizador.

       *Tela: Lugares de Localizadores. Menu: Localizadores › Lugares › Listar.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``lugar_localizador_selecionar``
     - Abre a janela de seleção (lupa) de lugares de localizador, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``revisao_avaliacao_consultar``
     - Lê uma revisão de avaliação documental, para mostrar na tela ou para uso de outra operação.

       *Tela: Revisão Avaliação.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``revisao_avaliacao_pesquisar``
     - Pesquisa revisões de avaliação documental.

       *Tela: Revisão Avaliação Documental. Menu: Avaliação Documental › Revisão.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``tipo_localizador_consultar``
     - Lê um tipo de localizador, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``tipo_localizador_listar``
     - Lista os tipos de localizador.

       *Tela: Tipos de Localizadores. Menu: Localizadores › Tipos › Listar.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``tipo_localizador_selecionar``
     - Abre a janela de seleção (lupa) de tipos de localizador, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``tipo_suporte_consultar``
     - Lê um tipo de suporte (meio físico), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``tipo_suporte_listar``
     - Lista os tipos de suporte.

       *Tela: Tipos de Suporte. Menu: Localizadores › Suportes › Listar.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``tipo_suporte_selecionar``
     - Abre a janela de seleção (lupa) de tipos de suporte, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``andamento_situacao_consultar``
     - Lê um andamento de ponto de controle, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``andamento_situacao_gerenciar``
     - Abre o ponto de controle de um processo para lançar ou trocar.

       *Tela: Gerenciar Ponto de Controle.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``andamento_situacao_listar``
     - Lista os andamentos de ponto de controle.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``controle_interno_consultar``
     - Lê um critério de controle interno, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Critério de Controle Interno.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``controle_interno_listar``
     - Lista os critérios de controle interno.

       *Tela: Critérios de Controle Interno. Menu: Administração › Critérios de Controle Interno.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``email_sistema_consultar``
     - Lê um modelo de e-mail do sistema, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar E-mail do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``email_sistema_listar``
     - Lista os modelos de e-mail do sistema.

       *Tela: E-mails do Sistema. Menu: Administração › E-mails do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``feed_listar``
     - Lista os itens pendentes de indexação na pesquisa.

       *Tela: Feeds.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``indexacao_base_conhecimento_listar``
     - Pelo nome: lista as indexações de bases de conhecimento na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_protocolo_listar``
     - Pelo nome: lista as indexações de protocolos na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_publicacao_listar``
     - Pelo nome: lista as indexações de publicações na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_acesso_usuario_listar``
     - Lista os registros de acessos de usuários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_consultar``
     - Lê um agendamento de tarefa, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Agendamento.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_listar``
     - Lista os agendamentos de tarefas.

       *Tela: Agendamentos de Tarefas. Menu: Infra › Agendamentos.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_cache_consultar``
     - Lê um item do cache do sistema, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_cache_listar``
     - Lista os itens do cache do sistema.

       *Sem tela própria: conferido dentro de outras operações. Menu: Infra › Cache em Memória.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_sessao_listar``
     - Lista os atributos de sessão do usuário.

       *Tela: Atributos de Sessão.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_auditoria_listar``
     - Consultar a auditoria (Infra > Auditoria).

       *Tela: Auditoria. Menu: Infra › Auditoria.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_banco_comparar``
     - Compara a estrutura do banco com a esperada pela versão.

       *Tela: Comparação de Bancos. Menu: Infra › Comparação de Bancos.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_captcha_listar``
     - Lista os registros de acesso com captcha.

       *Tela: Acessos Captcha. Menu: Infra › Captcha.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``infra_editor_comentario_consultar``
     - Lê um comentário no texto do editor, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_editor_comentario_listar``
     - Lista os comentários no texto do editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_erro_php_listar``
     - Lista os erros de PHP registrados.

       *Tela: Erros do PHP. Menu: Infra › Erros do PHP.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_log_listar``
     - Lista os registros de log do sistema.

       *Tela: Logs. Menu: Infra › Log.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_navegador_listar``
     - Lista os navegadores usados no acesso.

       *Tela: Navegadores. Menu: Infra › Navegadores.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_parametro_consultar``
     - Lê um parâmetro do sistema, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Parâmetro.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_parametro_listar``
     - Lista os parâmetros do sistema.

       *Tela: Parâmetros. Menu: Infra › Parâmetros.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_parametro_selecionar``
     - Abre a janela de seleção (lupa) de parâmetros do sistema, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_regra_auditoria_consultar``
     - Lê uma regra de auditoria replicada do SIP, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_regra_auditoria_listar``
     - Lista as regras de auditoria replicadas do SIP.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_regra_auditoria_recurso_listar``
     - Lista os recursos de regras de auditoria replicadas.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_sequencia_consultar``
     - Lê uma sequência numérica do banco, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Sequência.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_sequencia_listar``
     - Lista as sequências numéricas do banco.

       *Tela: Sequências. Menu: Infra › Sequências.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``modulo_listar``
     - Lista os módulos instalados.

       *Tela: Módulos. Menu: Infra › Módulos.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``monitoramento_servico_listar``
     - Lista os registros de chamadas a serviços de integração.

       *Tela: Monitoramento de Serviços. Menu: Administração › Sistemas › Monitoramento de Serviços.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``operacao_servico_consultar``
     - Lê uma operação liberada a serviço de integração, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Operação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``operacao_servico_listar``
     - Lista as operações liberadas a serviços de integração.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``parametro_acao_federacao_consultar``
     - Lê um parâmetro de ação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``parametro_acao_federacao_listar``
     - Lista os parâmetros de ações do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``replicacao_federacao_consultar``
     - Lê uma replicação para o SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``replicacao_federacao_listar``
     - Lista as replicações para o SEI Federação.

       *Tela: Replicações para o SEI Federação. Menu: Infra › Replicações Federação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``servico_consultar``
     - Lê um serviço de integração (web service), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Serviço.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``servico_listar``
     - Lista os serviços de integração.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``tarefa_configurar_historico``
     - Configura quais tipos de andamento aparecem no histórico resumido.

       *Tela: Configuração do Histórico.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``tarefa_consultar``
     - Lê um tipo de andamento (texto do histórico), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``tarefa_instalacao_consultar``
     - Lê um tipo de andamento de instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``tarefa_instalacao_listar``
     - Lista os tipos de andamento de instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``tarefa_listar``
     - Lista os tipos de andamento.

       *Tela: Configuração do Histórico. Menu: Administração › Histórico.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``assinatura_sso_consultar``
     - Lê uma assinatura por login único (SSO), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Assinatura SSO.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``assinatura_sso_listar``
     - Lista as assinaturas por login único (SSO).

       *Tela: Assinaturas SSO.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``codigo_bloqueio_consultar``
     - Lê um código de bloqueio da autenticação em dois fatores, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``codigo_bloqueio_listar``
     - Lista os códigos de bloqueio da autenticação em dois fatores.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``email_sistema_consultar``
     - Lê um modelo de e-mail do sistema, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar E-mail do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``email_sistema_listar``
     - Lista os modelos de e-mail do sistema.

       *Tela: E-mails do Sistema. Menu: E-mails do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``infra_acesso_usuario_listar``
     - Lista os registros de acessos de usuários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_agendamento_tarefa_consultar``
     - Lê um agendamento de tarefa, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Agendamento.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_agendamento_tarefa_listar``
     - Lista os agendamentos de tarefas.

       *Tela: Agendamentos de Tarefas. Menu: Infra › Agendamentos.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_atributo_cache_consultar``
     - Lê um item do cache do sistema, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_atributo_cache_listar``
     - Lista os itens do cache do sistema.

       *Sem tela própria: conferido dentro de outras operações. Menu: Infra › Cache em Memória.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_banco_comparar``
     - Compara a estrutura do banco do SIP com a esperada pela versão.

       *Tela: Comparação de Bancos. Menu: Infra › Comparação de Bancos.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_captcha_listar``
     - Lista os registros de acesso com captcha.

       *Tela: Acessos Captcha. Menu: Infra › Captcha.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``infra_erro_php_listar``
     - Lista os erros de PHP registrados.

       *Tela: Erros do PHP. Menu: Infra › Erros do PHP.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_log_listar``
     - Lista os registros de log do sistema.

       *Tela: Logs. Menu: Infra › Log.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_parametro_consultar``
     - Lê um parâmetro do sistema, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Parâmetro.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_parametro_listar``
     - Lista os parâmetros do sistema.

       *Tela: Parâmetros. Menu: Infra › Parâmetros.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_sequencia_consultar``
     - Lê uma sequência numérica do banco, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Sequência.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_sequencia_listar``
     - Lista as sequências numéricas do banco.

       *Tela: Sequências. Menu: Infra › Sequências.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``modulo_listar``
     - Lista os módulos instalados.

       *Tela: Módulos. Menu: Infra › Módulos.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``rel_grupo_perfil_perfil_consultar``
     - Lê um perfil em grupo de perfis, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_grupo_perfil_perfil_listar``
     - Lista os perfis em grupos de perfis.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_grupo_perfil_perfil_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de perfis em grupos de perfis, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``rel_orgao_autenticacao_listar``
     - Lista os servidores de autenticação de órgãos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_sistema_servico_sso_consultar``
     - Lê um serviço de login único liberado para sistema, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_sistema_servico_sso_listar``
     - Lista os serviços de login único liberados para sistemas.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_sistema_servico_sso_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de serviços de login único liberados para sistemas, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``servico_sso_consultar``
     - Lê um serviço de login único (SSO), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Serviço SSO.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servico_sso_listar``
     - Lista os serviços de login único (SSO).

       *Tela: Serviços de Login Único  (Single Sign-On). Menu: Login Único SSO › Serviços.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servico_sso_selecionar``
     - Abre a janela de seleção (lupa) de serviços de login único (SSO), para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``servidor_autenticacao_consultar``
     - Lê um servidor de autenticação (LDAP ou AD), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Servidor de Autenticação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servidor_autenticacao_listar``
     - Lista os servidores de autenticação.

       *Tela: Servidores de Autenticação. Menu: Servidores de Autenticação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servidor_autenticacao_selecionar``
     - Abre a janela de seleção (lupa) de servidores de autenticação, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``tipo_permissao_consultar``
     - Lê um tipo de permissão, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``tipo_permissao_listar``
     - Lista os tipos de permissão.

       *Sem tela própria: conferido dentro de outras operações. Menu: Permissões › Tipos › Listar.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``codigo_acesso_consultar``
     - Lê uma habilitação de autenticação em dois fatores, para mostrar na tela ou para uso de outra operação.

       *Tela: Habilitação de Autenticação em 2 Fatores.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``codigo_acesso_listar``
     - Lista as habilitações de autenticação em dois fatores.

       *Tela: Habilitações de Autenticação em 2 Fatores (2FA). Menu: Habilitações 2FA.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``dispositivo_acesso_consultar``
     - Lê um dispositivo liberado na autenticação em dois fatores, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``dispositivo_acesso_listar``
     - Lista os dispositivos liberados na autenticação em dois fatores.

       *Sem tela própria: conferido dentro de outras operações.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``login_consultar``
     - Lê um registro de login, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Acesso.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``login_listar``
     - Consultar acessos (logins) por sistema e usuário.

       *Tela: Acessos. Menu: Acessos.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``login_sso_consultar``
     - Lê uma autenticação por login único (SSO), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Autenticação SSO.*
     - Login, sessão e senha
     - sim
     - 
   * - SIP
     - ``login_sso_listar``
     - Lista as autenticações por login único (SSO).

       *Tela: Autenticações SSO. Menu: Login Único SSO › Autenticações.*
     - Login, sessão e senha
     - sim
     - 
   * - SEI
     - ``acompanhamento_detalhar_ouvidoria``
     - Detalha o acompanhamento de processos de ouvidoria.

       *Tela: Acompanhamento da Ouvidoria.*
     - Ouvidoria
     - não
     - Geral
   * - SEI
     - ``acompanhamento_listar_ouvidoria``
     - Lista o acompanhamento de processos de ouvidoria.

       *Sem tela própria: conferido dentro de outras operações. Menu: Acompanhamento Ouvidoria.*
     - Ouvidoria
     - sim
     - Geral
   * - SEI
     - ``estatisticas_detalhar_ouvidoria``
     - Detalha a estatística de ouvidoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - não
     - 
   * - SEI
     - ``solicitacao_ouvidoria_consultar``
     - Lê uma solicitação de ouvidoria, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - sim
     - 
   * - SEI
     - ``solicitacao_ouvidoria_listar``
     - Lista as solicitações de ouvidoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - sim
     - 
   * - SEI
     - ``solicitacao_ouvidoria_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de solicitações de ouvidoria, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Ouvidoria
     - não
     - 
   * - SIP
     - ``administrador_sistema_listar``
     - Lista os administradores de sistema.

       *Sem tela própria: conferido dentro de outras operações. Menu: Sistemas › Administradores.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``coordenador_perfil_listar``
     - Lista os coordenadores de perfil.

       *Sem tela própria: conferido dentro de outras operações. Menu: Perfis › Coordenadores.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``coordenador_unidade_listar``
     - Lista os coordenadores de unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: Unidades › Coordenadores.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``grupo_perfil_consultar``
     - Lê um grupo de perfis, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Grupo de Perfil.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``grupo_perfil_listar``
     - Lista os grupos de perfis.

       *Tela: Grupos de Perfis.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``grupo_perfil_selecionar``
     - Abre a janela de seleção (lupa) de grupos de perfis, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - não
     - 
   * - SIP
     - ``perfil_comparar``
     - Compara os recursos de dois perfis.

       *Tela: Comparar Perfil. Menu: Perfis › Comparar.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``perfil_consultar``
     - Lê um perfil, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``perfil_listar``
     - Lista os perfis.

       *Tela: Perfis. Menu: Perfis › Listar.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``perfil_montar``
     - Escolhe os recursos e itens de menu de um perfil.

       *Tela: Montar Perfil. Menu: Perfis › Montar.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``permissao_consultar``
     - Lê uma permissão (perfil dado a usuário numa unidade), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``rel_perfil_item_menu_listar``
     - Lista os itens de menu de perfis.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``rel_perfil_recurso_listar``
     - Lista os recursos de perfis.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SEI
     - ``estatisticas_consultar``
     - Lê um dado de estatística, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``estatisticas_detalhar_arquivamento``
     - Detalha a estatística de arquivamento por localizador.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``estatisticas_detalhar_desempenho``
     - Detalha a estatística de desempenho de processos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``estatisticas_detalhar_desempenho_procedimento``
     - Detalha a estatística de desempenho de um processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``estatisticas_detalhar_unidade``
     - Detalha a estatística da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``estatisticas_listar``
     - Lista os dados de estatística.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``inspecao_administrativa_detalhar``
     - Detalha um item da inspeção administrativa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``inspecao_administrativa_geral``
     - Gera a inspeção administrativa geral.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``inspecao_administrativa_orgao``
     - Gera a inspeção administrativa por órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``pesquisa_consultar``
     - Lê uma pesquisa salva, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Pesquisa.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``pesquisa_listar``
     - Lista as pesquisas salvas.

       *Tela: Pesquisas.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``pesquisa_selecionar``
     - Abre a janela de seleção (lupa) de pesquisas salvas, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``pesquisa_solr_ajuda``
     - Mostra a ajuda da pesquisa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``protocolo_pesquisa_rapida``
     - Pesquisa rápida pelo número do protocolo (campo de pesquisa do topo).

       *Tela: Pesquisa.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``protocolo_pesquisar``
     - Pesquisar processos e documentos.

       *Sem tela própria: conferido dentro de outras operações. Menu: Pesquisa.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``arvore_navegar``
     - Navega pela árvore do processo (abre os nós de documentos e processos anexados).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``assunto_consultar``
     - Lê um assunto da tabela de classificação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``assunto_listar``
     - Lista os assuntos da tabela de classificação.

       *Tela: Assuntos.*
     - Processo
     - sim
     - 
   * - SEI
     - ``assunto_proxy_consultar``
     - Lê uma pesquisa de assunto por palavra, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``assunto_proxy_listar``
     - Lista as pesquisas de assunto por palavra.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``assunto_selecionar``
     - Abre a janela de seleção (lupa) de assuntos da tabela de classificação, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``observacao_consultar``
     - Lê uma observação da unidade sobre o protocolo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``observacao_listar``
     - Lista as observações das unidades sobre os protocolos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``observacao_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de observações das unidades sobre os protocolos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``participante_consultar``
     - Lê um interessado de protocolo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``participante_listar``
     - Lista os interessados de protocolos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``participante_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de interessados de protocolos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_acervo_sigilosos_global``
     - Lista os processos sigilosos de todas as unidades.

       *Tela: Acervo Global de Processos Sigilosos. Menu: Administração › Acervo Global de Sigilosos.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_acervo_sigilosos_unidade``
     - Lista os processos sigilosos com credencial na unidade.

       *Tela: Acervo de Processos Sigilosos da Unidade. Menu: Relatórios › Acervo de Sigilosos da Unidade.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_analisar``
     - Pelo nome: analisa o processo para a avaliação documental.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_atribuicao_listar``
     - Lista as atribuições de processos a usuários.

       *Tela: Atribuições de Processos.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_configurar_detalhe``
     - Configura as colunas da visualização detalhada do Controle de Processos.

       *Tela: Configurar Detalhe.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_consultar``
     - Lê um processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_consultar_historico``
     - Mostra o histórico (andamentos) do processo.

       *Tela: Histórico do Processo.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_controlar``
     - Abre a tela Controle de Processos da unidade.

       *Tela: Controle de Processos. Menu: Controle de Processos.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_historico_total``
     - Mostra o histórico completo do processo, com todas as unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_linha_direta``
     - Marca ou desmarca o processo na linha direta da árvore (lista guardada na sessão do usuário, por unidade).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_listar``
     - Lista os processos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_listar_anexados``
     - Lista os processos anexados a um processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_listar_relacionamentos``
     - Lista os processos relacionados a um processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_paginar``
     - Pagina os documentos de um processo grande na árvore.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_pendencia_selecionar``
     - Abre a janela de seleção (lupa) de pendências de processos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_pesquisar``
     - Pesquisa documentos dentro de um processo.

       *Tela: Pesquisar no Processo.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_selecionar``
     - Abre a janela de seleção (lupa) de processos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_sobrestado_listar``
     - Lista os processos sobrestados.

       *Tela: Processos Sobrestados. Menu: Processos Sobrestados.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_trabalhar``
     - Abrir o processo pela lista ou pela pesquisa.

       *Tela: Processo.*
     - Processo
     - não
     - 
   * - SEI
     - ``protocolo_ciencia_listar``
     - Lista as ciências registradas em protocolos.

       *Tela: Ciências.*
     - Processo
     - não
     - 
   * - SEI
     - ``protocolo_consultar``
     - Lê um protocolo (processo ou documento), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``protocolo_listar``
     - Lista os protocolos (processos e documentos).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``protocolo_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de protocolos (processos e documentos), para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``rel_protocolo_assunto_consultar``
     - Lê um assunto de protocolo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_assunto_listar``
     - Lista os assuntos de protocolos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_atributo_listar``
     - Lista os valores de campos de formulário em protocolos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_dominio_consultar``
     - Pelo nome: lê um valor de lista em protocolo, para mostrar na tela ou para uso de outra operação.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``rel_protocolo_dominio_listar``
     - Pelo nome: lista os valores de lista em protocolos.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``rel_protocolo_dominio_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de valores de lista em protocolos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``rel_protocolo_protocolo_consultar``
     - Lê uma associação entre protocolos (documento no processo, anexação ou relacionamento), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_protocolo_listar``
     - Lista as associações entre protocolos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_unidade_listar``
     - Pelo nome: lista os vínculos entre protocolos e unidades.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``tabela_assuntos_consultar``
     - Lê uma tabela de assuntos, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Tabela de Assuntos.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tabela_assuntos_listar``
     - Lista as tabelas de assuntos.

       *Tela: Tabelas de Assuntos. Menu: Tabela de Assuntos.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_prioridade_consultar``
     - Lê um tipo de prioridade, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Tipo de Prioridade.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_prioridade_listar``
     - Lista os tipos de prioridade.

       *Tela: Tipos de Prioridade. Menu: Administração › Tipos de Prioridade › Listar.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_procedimento_consultar``
     - Lê um tipo de processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_procedimento_escolha_consultar``
     - Lê um tipo de processo escolhido pela unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_procedimento_escolha_listar``
     - Lista os tipos de processo escolhidos pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_procedimento_listar``
     - Lista os tipos de processo.

       *Tela: Tipos de Processo. Menu: Administração › Tipos de Processo › Listar.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_procedimento_selecionar``
     - Abre a janela de seleção (lupa) de tipos de processo, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``publicacao_consultar_agendamento``
     - Consulta o agendamento de publicação de um documento.

       *Tela: Consultar Publicação.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``publicacao_legado_consultar``
     - Lê uma publicação importada de sistema anterior, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``publicacao_legado_listar``
     - Lista as publicações importadas de sistema anterior.

       *Sem tela própria: conferido dentro de outras operações.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``publicacao_listar``
     - Lista as publicações de documentos.

       *Tela: Publicações e Agendamentos.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``secao_imprensa_nacional_consultar``
     - Lê uma seção de veículo da Imprensa Nacional, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Seção do Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``secao_imprensa_nacional_listar``
     - Lista as seções de veículos da Imprensa Nacional.

       *Tela: Seções do Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``secao_imprensa_nacional_selecionar``
     - Abre a janela de seleção (lupa) de seções de veículos da Imprensa Nacional, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Publicação e imprensa
     - não
     - 
   * - SEI
     - ``veiculo_imprensa_nacional_consultar``
     - Lê um veículo da Imprensa Nacional, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``veiculo_imprensa_nacional_listar``
     - Lista os veículos da Imprensa Nacional.

       *Tela: Veículos da Imprensa Nacional. Menu: Administração › Veículos de Publicação › Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``veiculo_imprensa_nacional_selecionar``
     - Abre a janela de seleção (lupa) de veículos da Imprensa Nacional, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Publicação e imprensa
     - não
     - 
   * - SEI
     - ``veiculo_publicacao_consultar``
     - Lê um veículo de publicação, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Veículo de Publicação.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``veiculo_publicacao_listar``
     - Lista os veículos de publicação.

       *Tela: Veículos de Publicação. Menu: Administração › Veículos de Publicação › Listar.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``veiculo_publicacao_selecionar``
     - Abre a janela de seleção (lupa) de veículos de publicação, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Publicação e imprensa
     - não
     - 
   * - SIP
     - ``item_menu_listar``
     - Lista os itens de menu.

       *Sem tela própria: conferido dentro de outras operações. Menu: Menus › Montar.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SIP
     - ``menu_listar``
     - Lista os menus.

       *Sem tela própria: conferido dentro de outras operações. Menu: Menus › Listar.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SIP
     - ``recurso_consultar``
     - Lê um recurso (ação de sistema controlada por permissão), para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Recurso.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SIP
     - ``recurso_listar``
     - Lista os recursos.

       *Tela: Recursos. Menu: Recursos › Listar.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SIP
     - ``recurso_selecionar_auditoria``
     - Abre a seleção de recursos para a regra de auditoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - não
     - 
   * - SIP
     - ``sistema_consultar``
     - Lê um sistema, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SIP
     - ``sistema_listar``
     - Lista os sistemas.

       *Tela: Sistemas. Menu: Sistemas › Listar.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SIP
     - ``sistema_servico_selecionar``
     - Abre a janela de seleção (lupa) de serviços de sistema, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - não
     - 
   * - SEI
     - ``agente_carregar``
     - Pelo nome: carrega agente (sem uso identificado).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``ajuda_variaveis_secao_modelo``
     - Mostra as variáveis que podem ser usadas nas seções de modelo de documento.

       *Tela: Variáveis Disponíveis na Seção.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``alerta_consultar``
     - Lê um alerta, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``alerta_listar``
     - Lista os alertas.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andam_plano_trab_consultar``
     - Lê um atributo de andamento de plano de trabalho, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andam_plano_trab_listar``
     - Lista os atributos de andamento de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andamento_consultar``
     - Lê um atributo de andamento (detalhe gravado no histórico), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andamento_listar``
     - Lista os atributos de andamento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_consultar``
     - Lê um campo de formulário, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Campo.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_instalacao_consultar``
     - Lê um atributo de andamento de instalação do SEI Federação, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_instalacao_listar``
     - Lista os atributos de andamento de instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_listar``
     - Lista os campos de formulário.

       *Tela: Campos.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_selecionar``
     - Abre a janela de seleção (lupa) de campos de formulário, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``aviso_consultar``
     - Lê um aviso exibido aos usuários, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Aviso.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``aviso_listar``
     - Lista os avisos exibidos aos usuários.

       *Tela: Avisos. Menu: Administração › Avisos.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``aviso_mostrar``
     - Mostra ao usuário os avisos ativos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``campo_pesquisa_consultar``
     - Lê um campo de pesquisa salva, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``campo_pesquisa_listar``
     - Lista os campos de pesquisa salva.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``categoria_consultar``
     - Lê uma categoria de contato, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Categoria.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``categoria_listar``
     - Lista as categorias de contato.

       *Tela: Categorias. Menu: Contatos › Categorias › Listar.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_consultar``
     - Lê um conjunto de estilos do editor, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_item_consultar``
     - Lê um item de conjunto de estilos, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_item_listar``
     - Lista os itens de conjunto de estilos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_listar``
     - Lista os conjuntos de estilos do editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_consultar``
     - Lê um valor de lista de campo de formulário, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_listar``
     - Lista os valores de lista de campo de formulário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de valores de lista de campo de formulário, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``feriado_consultar``
     - Lê um feriado, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Feriado.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``feriado_listar``
     - Lista os feriados.

       *Tela: Feriados. Menu: Administração › Feriados.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_email_consultar``
     - Lê um grupo de e-mail da unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_email_institucional_consultar``
     - Lê um grupo de e-mail institucional, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_email_institucional_listar``
     - Lista os grupos de e-mail institucionais.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › E-Mail › Listar.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_email_institucional_selecionar``
     - Abre a janela de seleção (lupa) de grupos de e-mail institucionais, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_email_listar``
     - Lista os grupos de e-mail da unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: E-Mail.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_email_selecionar``
     - Abre a janela de seleção (lupa) de grupos de e-mail da unidade, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_protocolo_modelo_consultar``
     - Lê um grupo de favoritos, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_protocolo_modelo_listar``
     - Lista os grupos de favoritos.

       *Tela: Grupos de Favoritos.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_serie_consultar``
     - Lê um grupo de tipos de documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_serie_listar``
     - Lista os grupos de tipos de documento.

       *Tela: Grupos de Tipos de Documento. Menu: Administração › Tipos de Documento › Grupos › Listar.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_serie_selecionar``
     - Abre a janela de seleção (lupa) de grupos de tipos de documento, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``imagem_formato_consultar``
     - Lê um formato de imagem permitido, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Formato de Imagem Permitido.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``imagem_formato_listar``
     - Lista os formatos de imagem permitidos.

       *Tela: Formatos de Imagem Permitidos. Menu: Administração › Editor › Formatos de Imagem Permitidos › Listar.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``mapeamento_assunto_consultar``
     - Lê um mapeamento entre assuntos de tabelas diferentes, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``mapeamento_assunto_gerenciar``
     - Gerencia o mapeamento de assuntos entre tabelas de assuntos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``mapeamento_assunto_listar``
     - Lista os mapeamentos entre assuntos de tabelas diferentes.

       *Tela: Mapeamentos de Assuntos.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_acesso_ext_protocolo_consultar``
     - Lê um vínculo entre acesso externo e protocolo liberado, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_acesso_ext_protocolo_listar``
     - Lista os vínculos entre acesso externo e protocolos liberados.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_acesso_ext_serie_consultar``
     - Lê um vínculo entre acesso externo e tipo de documento liberado para peticionar, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_acesso_ext_serie_detalhar``
     - Mostra os tipos de documento liberados para o usuário externo incluir.

       *Tela: Tipos de Documentos Liberados para Inclusão.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_acesso_ext_serie_listar``
     - Lista os vínculos entre acesso externo e tipos de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_assinante_unidade_consultar``
     - Lê um vínculo entre assinatura de unidade e unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_assinante_unidade_listar``
     - Lista os vínculos entre assinaturas de unidade e unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_aviso_orgao_consultar``
     - Lê um vínculo entre aviso e órgão, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_aviso_orgao_listar``
     - Lista os vínculos entre avisos e órgãos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_base_conhec_tipo_proced_listar``
     - Lista os vínculos entre bases de conhecimento e tipos de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_orgao_listar``
     - Lista os órgãos de critérios de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_serie_listar``
     - Lista os tipos de documento de critérios de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_tipo_proc_listar``
     - Lista os tipos de processo de critérios de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_unidade_listar``
     - Lista as unidades de critérios de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_contato_consultar``
     - Lê um contato em grupo de contatos, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_contato_listar``
     - Lista os contatos em grupos de contatos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_contato_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de contatos em grupos de contatos, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_grupo_fed_orgao_fed_listar``
     - Lista os órgãos em grupos do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_fed_orgao_fed_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de órgãos em grupos do SEI Federação, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_grupo_unidade_unidade_listar``
     - Lista as unidades em grupos de unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_documento_consultar``
     - Lê um documento vinculado a item de etapa, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_documento_listar``
     - Lista os documentos vinculados a itens de etapa.

       *Tela: Documentos da Unidade.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_documento_selecionar``
     - Abre a janela de seleção (lupa) de documentos vinculados a itens de etapa, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_item_etapa_serie_consultar``
     - Lê um tipo de documento de item de etapa, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_serie_listar``
     - Lista os tipos de documento de itens de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_unidade_consultar``
     - Lê uma unidade de item de etapa, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_unidade_listar``
     - Lista as unidades de itens de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_orgao_pesquisa_consultar``
     - Lê um órgão liberado na pesquisa de outro órgão, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_orgao_pesquisa_listar``
     - Lista os órgãos liberados na pesquisa de outros órgãos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_mod_cj_estilos_item_consultar``
     - Lê um item de conjunto de estilos em seção de modelo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_mod_cj_estilos_item_listar``
     - Lista os itens de conjunto de estilos em seções de modelo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_modelo_estilo_consultar``
     - Lê um estilo permitido em seção de modelo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_modelo_estilo_listar``
     - Lista os estilos permitidos em seções de modelo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_modelo_estilo_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de estilos permitidos em seções de modelo, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_serie_assunto_consultar``
     - Lê um assunto sugerido para tipo de documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_assunto_listar``
     - Lista os assuntos sugeridos para tipos de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_plano_trabalho_consultar``
     - Lê um tipo de documento de plano de trabalho, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_plano_trabalho_listar``
     - Lista os tipos de documento de planos de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_veiculo_publicacao_consultar``
     - Lê um veículo de publicação de tipo de documento, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_veiculo_publicacao_listar``
     - Lista os veículos de publicação de tipos de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_sinalizacao_fed_unidade_consultar``
     - Pelo nome: lê uma sinalização do SEI Federação por unidade, para mostrar na tela ou para uso de outra operação.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_sinalizacao_fed_unidade_listar``
     - Pelo nome: lista as sinalizações do SEI Federação por unidade.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_situacao_unidade_consultar``
     - Lê uma unidade de ponto de controle, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_situacao_unidade_listar``
     - Lista as unidades de pontos de controle.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_tipo_procedimento_assunto_consultar``
     - Lê um assunto sugerido para tipo de processo, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_tipo_procedimento_assunto_listar``
     - Lista os assuntos sugeridos para tipos de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_acomp_listar``
     - Lista os usuários em grupos de acompanhamento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_acomp_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de usuários em grupos de acompanhamento, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_usuario_marcador_listar``
     - Lista os marcadores do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_marcador_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de marcadores do usuário, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_usuario_tipo_prioridade_listar``
     - Lista os tipos de prioridade do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_prioridade_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de tipos de prioridade do usuário, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_usuario_tipo_proced_listar``
     - Lista os tipos de processo do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_proced_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de tipos de processo do usuário, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_usuario_usuario_unidade_listar``
     - Lista os usuários de atribuição preferidos na unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_usuario_unidade_selecionar``
     - Pelo nome: abre a janela de seleção (lupa) de usuários de atribuição preferidos na unidade, para escolher em outra tela.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``siscom_grupo_listar``
     - Pelo nome: lista os grupos do SISCOM.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``situacao_consultar``
     - Lê um ponto de controle, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Ponto de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``situacao_listar``
     - Lista os pontos de controle.

       *Tela: Pontos de Controle. Menu: Administração › Pontos de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``tipo_proced_restricao_consultar``
     - Lê uma restrição de tipo de processo por órgão ou unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``tipo_proced_restricao_listar``
     - Lista as restrições de tipo de processo por órgão ou unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``email_unidade_consultar``
     - Lê um e-mail da unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``email_unidade_listar``
     - Lista os e-mails da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``grupo_unidade_consultar``
     - Lê um grupo de unidades da unidade (envio), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``grupo_unidade_institucional_consultar``
     - Lê um grupo de unidades institucional, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``grupo_unidade_institucional_listar``
     - Lista os grupos de unidades institucionais.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Envio › Listar.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``grupo_unidade_institucional_selecionar``
     - Abre a janela de seleção (lupa) de grupos de unidades institucionais, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``grupo_unidade_listar``
     - Lista os grupos de unidades da unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: Envio.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``grupo_unidade_selecionar``
     - Abre a janela de seleção (lupa) de grupos de unidades da unidade, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``orgao_consultar``
     - Lê um órgão, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Órgão.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``orgao_historico_consultar``
     - Lê um histórico de sigla e descrição do órgão, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Histórico do Órgão.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``orgao_historico_listar``
     - Lista os históricos de sigla e descrição dos órgãos.

       *Tela: Histórico do Órgão.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``orgao_listar``
     - Lista os órgãos.

       *Tela: Órgãos. Menu: Administração › Órgãos.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``orgao_selecionar``
     - Abre a janela de seleção (lupa) de órgãos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``rel_unidade_tipo_contato_listar``
     - Lista os tipos de contato liberados para unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_consultar``
     - Lê uma unidade, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_historico_consultar``
     - Lê um histórico de sigla e descrição da unidade, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Histórico da Unidade.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_historico_listar``
     - Lista os históricos de sigla e descrição das unidades.

       *Tela: Histórico da Unidade.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_listar``
     - Lista as unidades.

       *Tela: Unidades. Menu: Administração › Unidades › Listar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_publicacao_consultar``
     - Lê uma unidade autorizada a publicar, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_publicacao_listar``
     - Lista as unidades autorizadas a publicar.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_selecionar_envio_processo``
     - Abre a seleção de unidade de destino no envio de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``unidade_selecionar_orgao``
     - Abre a seleção de unidades do órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``unidade_selecionar_outras``
     - Abre a seleção de unidades de outros órgãos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``unidade_selecionar_reabertura_processo``
     - Abre a seleção de unidade para reabrir o processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``unidade_selecionar_todas``
     - Abre a seleção de unidades de todos os órgãos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``unidade_tramitacao_selecionar``
     - Abre a janela de seleção (lupa) de unidades de tramitação dos processos, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``usuario_consultar``
     - Lê um usuário, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``usuario_listar``
     - Lista os usuários.

       *Tela: Usuários. Menu: Administração › Usuários › Listar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``usuario_selecionar``
     - Abre a janela de seleção (lupa) de usuários, para escolher em outra tela.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``usuario_selecionar_contato``
     - Abre a seleção de usuário a partir do contato.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``usuario_sistema_consultar``
     - Lê um usuário de sistema (integração por serviço), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``usuario_sistema_listar``
     - Lista os usuários de sistema.

       *Tela: Sistemas. Menu: Administração › Sistemas › Listar.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SIP
     - ``hierarquia_consultar``
     - Lê uma hierarquia de unidades, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``hierarquia_listar``
     - Lista as hierarquias de unidades.

       *Tela: Hierarquias. Menu: Hierarquias › Listar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``orgao_consultar``
     - Lê um órgão, para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``orgao_listar``
     - Lista os órgãos.

       *Sem tela própria: conferido dentro de outras operações. Menu: Órgãos › Listar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``rel_hierarquia_unidade_listar``
     - Lista as unidades na hierarquia.

       *Tela: Montar Hierarquia. Menu: Hierarquias › Montar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``unidade_consultar``
     - Lê uma unidade, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Unidade.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``unidade_listar``
     - Lista as unidades.

       *Tela: Unidades. Menu: Unidades › Listar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``usuario_consultar``
     - Lê um usuário, para mostrar na tela ou para uso de outra operação.

       *Tela: Consultar Usuário.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``usuario_historico_consultar``
     - Lê um histórico de operações sobre usuário (bloqueio, 2FA), para mostrar na tela ou para uso de outra operação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``usuario_historico_listar``
     - Lista os históricos de operações sobre usuários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``usuario_listar``
     - Lista os usuários.

       *Tela: Usuários. Menu: Usuários › Listar.*
     - Usuário, unidade e órgão
     - sim
     - 

Criar
-----

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``acesso_externo_cadastrar``
     - Conceder acesso externo ao processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``termo_uso_cadastrar``
     - Cadastra um novo termo de uso do usuário externo.

       *Tela: Novo Termo de Uso.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``termo_uso_clonar``
     - Cria um termo de uso a partir de outro.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``usuario_externo_cadastrar``
     - Pelo nome: cadastra um novo usuário externo.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``usuario_externo_gov_br_cadastrar``
     - Cadastra um novo vínculo de usuário externo com a conta gov.br.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``acompanhamento_cadastrar``
     - Cadastra um novo acompanhamento especial.

       *Tela: Novo Acompanhamento Especial.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``andamento_instalacao_cadastrar``
     - Cadastra um novo andamento de instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_marcador_cadastrar``
     - Cadastra um novo marcador aplicado a processo.

       *Tela: Adicionar Marcador.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_plano_trabalho_lancar``
     - Lança um andamento em item de plano de trabalho do processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``anotacao_cadastrar``
     - Cadastra uma nova anotação de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``anotacao_registrar``
     - Registra ou altera a anotação da unidade em um processo.

       *Tela: Anotações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``atividade_gerar``
     - Grava um andamento no histórico do processo ou atualiza um andamento existente.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``comentario_cadastrar``
     - Cadastra um novo comentário de processo.

       *Tela: Novo Comentário.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``controle_prazo_cadastrar``
     - Cadastra um novo controle de prazo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``controle_unidade_gerar``
     - Gera o relatório de pontos de controle da unidade.

       *Sem tela própria: conferido dentro de outras operações. Menu: Pontos de Controle.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``etapa_trabalho_cadastrar``
     - Cadastra uma nova etapa de plano de trabalho.

       *Tela: Nova Etapa de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``grupo_acompanhamento_cadastrar``
     - Cadastra um novo grupo de acompanhamento especial.

       *Tela: Novo Grupo de Acompanhamento.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_cadastrar``
     - Cadastra um novo item de etapa de plano de trabalho.

       *Tela: Novo Item da Etapa.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_incluir_documento``
     - Gera documento ligado a item de etapa do plano de trabalho.

       *Tela: Gerar Documento do Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - não
     - 
   * - SEI
     - ``marcador_cadastrar``
     - Cadastra um novo marcador.

       *Tela: Novo Marcador.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_cadastrar``
     - Cadastra um novo plano de trabalho.

       *Tela: Novo Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_clonar``
     - Cria um plano de trabalho a partir de outro.

       *Tela: Clonar Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``reabertura_programada_cadastrar``
     - Cadastra uma nova reabertura programada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``reabertura_programada_registrar``
     - Programa a reabertura do processo numa data.

       *Tela: Reabertura Programada.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``retorno_programado_cadastrar``
     - Cadastra um novo retorno programado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``assinante_cadastrar``
     - Cadastra uma nova assinatura de unidade (cargo e função para assinar).

       *Tela: Nova Assinatura de Unidade.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``assinatura_cadastrar``
     - Cadastra uma nova assinatura de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``cargo_cadastrar``
     - Cadastra um novo cargo.

       *Tela: Novo Cargo. Menu: Contatos › Cargos › Novo.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``tarja_assinatura_upload``
     - Envia a imagem de uma tarja de assinatura.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - não
     - 
   * - SEI
     - ``auditoria_protocolo_cadastrar``
     - Cadastra um novo registro temporário de visualização de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SIP
     - ``infra_auditoria_cadastrar``
     - Cadastra um novo registro de auditoria.

       *Tela: Novo Dado de Auditoria.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``infra_regra_auditoria_cadastrar``
     - Cadastra uma nova regra de auditoria replicada do SIP.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``infra_regra_auditoria_recurso_cadastrar``
     - Cadastra um novo recurso de regra de auditoria replicada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``regra_auditoria_cadastrar``
     - Cadastra uma nova regra de auditoria.

       *Tela: Nova Regra de Auditoria.*
     - Auditoria
     - sim
     - Geral
   * - SIP
     - ``rel_regra_auditoria_recurso_cadastrar``
     - Cadastra um novo recurso de regra de auditoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SEI
     - ``base_conhecimento_cadastrar``
     - Cadastra um novo procedimento da base de conhecimento.

       *Tela: Novo Procedimento.*
     - Base de conhecimento
     - sim
     - Geral
   * - SEI
     - ``base_conhecimento_nova_versao``
     - Cria nova versão de um procedimento da base de conhecimento.

       *Tela: Nova Versão do Procedimento.*
     - Base de conhecimento
     - sim
     - Geral
   * - SEI
     - ``base_conhecimento_upload_anexo``
     - Envia anexo para um procedimento da base de conhecimento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - não
     - 
   * - SEI
     - ``bloco_assinatura_cadastrar``
     - Cadastra um novo bloco de assinatura.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_cadastrar``
     - Cadastra um novo bloco.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``bloco_interno_cadastrar``
     - Cadastra um novo bloco interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_reuniao_cadastrar``
     - Cadastra um novo bloco de reunião.

       *Tela: Novo Bloco de Assinatura.*
     - Bloco
     - não
     - 
   * - SEI
     - ``grupo_bloco_cadastrar``
     - Cadastra um novo grupo de blocos.

       *Tela: Novo Grupo de Bloco.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``rel_bloco_protocolo_cadastrar``
     - Cadastra um novo protocolo incluído em bloco.

       *Tela: Novo Rel_Bloco_Protocolo.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_unidade_cadastrar``
     - Cadastra um novo vínculo entre bloco e unidade (disponibilização).

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_bloco_cadastrar``
     - Cadastra um novo usuário em grupo de blocos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``cidade_cadastrar``
     - Cadastra uma nova cidade.

       *Tela: Nova Cidade. Menu: Administração › Países, Estados e Cidades › Cidades › Nova.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``contato_cadastrar``
     - Cadastra um novo contato.

       *Tela: Novo Contato. Menu: Contatos › Novo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_cadastrar``
     - Cadastra um novo grupo de contatos da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_institucional_cadastrar``
     - Cadastra um novo grupo de contatos institucional.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Contatos › Novo.*
     - Contato
     - não
     - Geral
   * - SEI
     - ``pais_cadastrar``
     - Cadastra um novo país.

       *Tela: Novo País. Menu: Administração › Países, Estados e Cidades › Países › Novo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``tipo_contato_cadastrar``
     - Cadastra um novo tipo de contato.

       *Tela: Novo Tipo de Contato. Menu: Contatos › Tipos › Novo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``titulo_cadastrar``
     - Cadastra um novo título (de contato).

       *Tela: Novo Título. Menu: Contatos › Títulos › Novo.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tratamento_cadastrar``
     - Cadastra um novo tratamento (forma de tratamento do contato).

       *Tela: Novo Tratamento. Menu: Contatos › Tratamentos › Novo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``uf_cadastrar``
     - Cadastra um novo estado (UF).

       *Tela: Novo Estado. Menu: Administração › Países, Estados e Cidades › Estados › Novo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``vocativo_cadastrar``
     - Cadastra um novo vocativo.

       *Tela: Novo Vocativo. Menu: Contatos › Vocativos › Novo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``acesso_cadastrar``
     - Cadastra um novo registro de acesso a protocolo restrito ou sigiloso (credencial ou controle interno).

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``acesso_federacao_cadastrar``
     - Cadastra um novo acesso concedido pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``hipotese_legal_cadastrar``
     - Cadastra uma nova hipótese legal de restrição de acesso.

       *Tela: Nova Hipótese Legal. Menu: Administração › Hipóteses Legais › Nova.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``nivel_acesso_permitido_cadastrar``
     - Cadastra um novo nível de acesso permitido para tipo de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``anexo_cadastrar``
     - Cadastra um novo arquivo anexo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_geracao_cadastrar``
     - Cadastra um novo registro de geração de documento (modelo ou texto padrão usado).

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_gerar``
     - Incluir documento interno (gerado no editor).

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``documento_gerar_circular``
     - Gera um documento circular para vários destinatários.

       *Tela: Gerar Circular.*
     - Documento
     - não
     - Geral
   * - SEI
     - ``documento_gerar_multiplo``
     - Inclui o mesmo documento em vários processos de uma vez.

       *Tela: Incluir Documento em Processos.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_upload_anexo``
     - Envia o arquivo de um documento externo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``editor_imagem_upload``
     - Envia uma imagem para dentro do texto no editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``estilo_cadastrar``
     - Cadastra um novo estilo de formatação do editor.

       *Tela: Novo Estilo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``formulario_gerar``
     - Gera um formulário no processo.

       *Tela: Gerar Formulário.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``modelo_cadastrar``
     - Cadastra um novo modelo de documento (editor).

       *Tela: Novo Modelo. Menu: Administração › Editor › Modelos › Novo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``modelo_clonar``
     - Cria um modelo de documento a partir de outro.

       *Tela: Clonar Modelo. Menu: Administração › Editor › Modelos › Clonar.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``novidade_cadastrar``
     - Cadastra uma nova novidade (aviso de versão exibido aos usuários).

       *Tela: Nova Novidade.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``numeracao_cadastrar``
     - Cadastra uma nova numeração de documentos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``protocolo_modelo_cadastrar``
     - Cadastra um novo favorito (protocolo marcado como modelo).

       *Tela: Novo Favorito.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``secao_documento_cadastrar``
     - Cadastra uma nova seção do texto de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_modelo_cadastrar``
     - Cadastra uma nova seção de modelo de documento.

       *Tela: Nova Seção.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_cadastrar``
     - Cadastra um novo tipo de documento.

       *Tela: Novo Tipo de Documento. Menu: Administração › Tipos de Documento › Novo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_escolha_cadastrar``
     - Cadastra um novo tipo de documento escolhido pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_publicacao_cadastrar``
     - Cadastra um novo tipo de documento publicável no órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_restricao_cadastrar``
     - Cadastra uma nova restrição de tipo de documento por órgão ou unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``texto_padrao_interno_cadastrar``
     - Cadastra um novo texto padrão da unidade.

       *Tela: Novo Texto Padrão Interno.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_conferencia_cadastrar``
     - Cadastra um novo tipo de conferência de documento digitalizado.

       *Tela: Novo Tipo de Conferência. Menu: Administração › Tipos de Conferência › Novo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_formulario_cadastrar``
     - Cadastra um novo tipo de formulário.

       *Tela: Novo Tipo de Formulário. Menu: Administração › Tipos de Formulários › Novo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_formulario_clonar``
     - Cria um tipo de formulário a partir de outro.

       *Tela: Clonar Tipo de Formulário.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``versao_secao_documento_cadastrar``
     - Cadastra uma nova versão de seção de documento (o texto salvo a cada edição).

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``email_utilizado_cadastrar``
     - Cadastra um novo e-mail já usado pela unidade (sugestão no envio).

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - sim
     - Geral
   * - SEI
     - ``acao_federacao_cadastrar``
     - Cadastra uma nova ação do SEI Federação (pedido trocado entre instalações).

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``grupo_federacao_cadastrar``
     - Cadastra um novo grupo de órgãos do SEI Federação da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``grupo_federacao_institucional_cadastrar``
     - Cadastra um novo grupo de órgãos do SEI Federação institucional.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Federação › Novo.*
     - Federação
     - não
     - Geral
   * - SEI
     - ``instalacao_federacao_cadastrar``
     - Cadastra uma nova instalação do SEI Federação.

       *Tela: Enviar Solicitação de Registro.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``orgao_federacao_cadastrar``
     - Cadastra um novo órgão de outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``protocolo_federacao_cadastrar``
     - Cadastra um novo protocolo compartilhado pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``relatorio_federacao_gerar``
     - Gera o relatório de processos do SEI Federação.

       *Tela: Processos do SEI Federação. Menu: Administração › Federação › Processos.*
     - Federação
     - não
     - 
   * - SEI
     - ``sinalizacao_federacao_cadastrar``
     - Cadastra uma nova sinalização de processo recebido pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_cadastrar``
     - Cadastra uma nova unidade de outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_cadastrar``
     - Cadastra um novo usuário de outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``arquivo_extensao_cadastrar``
     - Cadastra uma nova extensão de arquivo permitida.

       *Tela: Nova Extensão de Arquivo. Menu: Administração › Extensões de Arquivos Permitidas › Nova.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``avaliacao_documental_cadastrar``
     - Cadastra uma nova avaliação documental.

       *Tela: Nova Avaliação Documental.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``cpad_composicao_cadastrar``
     - Pelo nome: cadastra um novo membro da CPAD.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Gestão documental e arquivamento
     - não
     - Gestão Documental
   * - SEI
     - ``edital_eliminacao_cadastrar``
     - Cadastra um novo edital de eliminação.

       *Tela: Novo Edital de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``edital_eliminacao_conteudo_cadastrar``
     - Cadastra um novo processo incluído em edital de eliminação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``edital_eliminacao_eliminados_gerar``
     - Gera a listagem dos processos eliminados de um edital.

       *Tela: Editais de Eliminação.*
     - Gestão documental e arquivamento
     - não
     - Gestão Documental
   * - SEI
     - ``edital_eliminacao_erro_cadastrar``
     - Cadastra um novo erro na eliminação de processo do edital.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_gerar``
     - Gera o documento do edital de eliminação.

       *Tela: Editais de Eliminação.*
     - Gestão documental e arquivamento
     - não
     - Gestão Documental
   * - SEI
     - ``lixeira_cadastrar``
     - Cadastra um novo documento na lixeira (excluído, ainda recuperável).

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``localizador_cadastrar``
     - Cadastra um novo localizador (caixa ou pasta de arquivo).

       *Tela: Novo Localizador. Menu: Localizadores › Novo.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``lugar_localizador_cadastrar``
     - Cadastra um novo lugar de localizador.

       *Tela: Novo Lugar de Localizador. Menu: Localizadores › Lugares › Novo.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``revisao_avaliacao_cadastrar``
     - Cadastra uma nova revisão de avaliação documental.

       *Tela: Revisão Avaliação.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``tipo_localizador_cadastrar``
     - Cadastra um novo tipo de localizador.

       *Tela: Novo Tipo de Localizador. Menu: Localizadores › Tipos › Novo.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``tipo_suporte_cadastrar``
     - Cadastra um novo tipo de suporte (meio físico).

       *Tela: Novo Tipo de Suporte. Menu: Localizadores › Suportes › Novo.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``andamento_situacao_lancar``
     - Pelo nome: lança o processo em um ponto de controle, gravando o andamento.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``controle_interno_cadastrar``
     - Cadastra um novo critério de controle interno.

       *Tela: Novo Critério de Controle Interno.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``feed_cadastrar``
     - Cadastra um novo item pendente de indexação na pesquisa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``indexacao_base_conhecimento_cadastrar``
     - Pelo nome: cadastra uma nova indexação de base de conhecimento na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_protocolo_cadastrar``
     - Pelo nome: cadastra uma nova indexação de protocolo na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_publicacao_cadastrar``
     - Pelo nome: cadastra uma nova indexação de publicação na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_cadastrar``
     - Cadastra um novo agendamento de tarefa.

       *Tela: Novo Agendamento.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_sessao_cadastrar``
     - Cadastra um novo atributo de sessão do usuário.

       *Tela: Novo Atributo de Sessão.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_auditoria_cadastrar``
     - Cadastra um novo registro de auditoria.

       *Tela: Novo Dado de Auditoria.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_editor_comentario_cadastrar``
     - Cadastra um novo comentário no texto do editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_parametro_cadastrar``
     - Cadastra um novo parâmetro do sistema.

       *Tela: Novo Parâmetro.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_regra_auditoria_cadastrar``
     - Cadastra uma nova regra de auditoria replicada do SIP.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_regra_auditoria_recurso_cadastrar``
     - Cadastra um novo recurso de regra de auditoria replicada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_sequencia_cadastrar``
     - Cadastra uma nova sequência numérica do banco.

       *Tela: Nova Sequência.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``operacao_servico_cadastrar``
     - Cadastra uma nova operação liberada a serviço de integração.

       *Tela: Nova Operação.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``parametro_acao_federacao_cadastrar``
     - Cadastra um novo parâmetro de ação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``replicacao_federacao_cadastrar``
     - Cadastra uma nova replicação para o SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``replicacao_federacao_replicar``
     - Executa a replicação de dados para o SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``servico_cadastrar``
     - Cadastra um novo serviço de integração (web service).

       *Tela: Novo Serviço.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``servico_gerar_chave_acesso``
     - Gera a chave de acesso de um serviço de integração.

       *Tela: Geração de Chave de Acesso.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``infra_agendamento_tarefa_cadastrar``
     - Cadastra um novo agendamento de tarefa.

       *Tela: Novo Agendamento.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_parametro_cadastrar``
     - Cadastra um novo parâmetro do sistema.

       *Tela: Novo Parâmetro.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_sequencia_cadastrar``
     - Cadastra uma nova sequência numérica do banco.

       *Tela: Nova Sequência.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``rel_grupo_perfil_perfil_cadastrar``
     - Cadastra um novo perfil em grupo de perfis.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_orgao_autenticacao_cadastrar``
     - Cadastra um novo servidor de autenticação de órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_sistema_servico_sso_cadastrar``
     - Cadastra um novo serviço de login único liberado para sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servico_sso_cadastrar``
     - Cadastra um novo serviço de login único (SSO).

       *Tela: Novo Serviço SSO.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``servico_sso_upload``
     - Envia o ícone de um serviço de login único (SSO).

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``servidor_autenticacao_cadastrar``
     - Cadastra um novo servidor de autenticação (LDAP ou AD).

       *Tela: Novo Servidor de Autenticação.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``tipo_permissao_cadastrar``
     - Cadastra um novo tipo de permissão.

       *Tela: Novo Tipo de Permissão. Menu: Permissões › Tipos › Novo.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``acompanhamento_gerar_grafico_ouvidoria``
     - Gera o gráfico do acompanhamento de ouvidoria.

       *Tela: Acompanhamento da Ouvidoria.*
     - Ouvidoria
     - sim
     - Geral
   * - SEI
     - ``gerar_estatisticas_ouvidoria``
     - Gera a estatística de ouvidoria.

       *Tela: Estatísticas da Unidade. Menu: Estatísticas › Ouvidoria.*
     - Ouvidoria
     - sim
     - Geral
   * - SEI
     - ``responder_formulario_ouvidoria``
     - Responde o formulário de ouvidoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - não
     - 
   * - SEI
     - ``solicitacao_ouvidoria_cadastrar``
     - Cadastra uma nova solicitação de ouvidoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - sim
     - Geral
   * - SIP
     - ``administrador_sistema_cadastrar``
     - Cadastra um novo administrador de sistema.

       *Tela: Novo Administrador.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``coordenador_perfil_cadastrar``
     - Cadastra um novo coordenador de perfil.

       *Tela: Novo Coordenador de Perfil.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``coordenador_unidade_cadastrar``
     - Cadastra um novo coordenador de unidade.

       *Tela: Novo Coordenador de Unidade.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``grupo_perfil_cadastrar``
     - Cadastra um novo grupo de perfis.

       *Tela: Novo Grupo de Perfil.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_cadastrar``
     - Cadastra um novo perfil.

       *Tela: Novo Perfil. Menu: Perfis › Novo.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_clonar``
     - Cria um perfil a partir de outro, com os mesmos recursos e menus.

       *Tela: Clonar Perfil. Menu: Perfis › Clonar.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_importar``
     - Importa perfis de outro sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``permissao_cadastrar``
     - Cadastra uma nova permissão (perfil dado a usuário numa unidade).

       *Tela: Nova Permissão. Menu: Permissões › Nova.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``permissao_copiar``
     - Copia as permissões de um usuário para outro.

       *Tela: Copiar Permissões.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``rel_perfil_item_menu_cadastrar``
     - Cadastra um novo item de menu de perfil.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``rel_perfil_recurso_cadastrar``
     - Cadastra um novo recurso de perfil.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SEI
     - ``estatisticas_cadastrar``
     - Cadastra um novo dado de estatística.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``gerar_estatisticas_arquivamento``
     - Gera a estatística de arquivamento.

       *Sem tela própria: conferido dentro de outras operações. Menu: Estatísticas › Arquivamento.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``gerar_estatisticas_desempenho_processos``
     - Gera a estatística de desempenho de processos.

       *Tela: Estatísticas de Desempenho de Processos. Menu: Estatísticas › Desempenho de Processos.*
     - Pesquisa, estatística e relatório
     - não
     - Geral
   * - SEI
     - ``gerar_estatisticas_unidade``
     - Gera a estatística da unidade.

       *Tela: Estatísticas Unidade. Menu: Estatísticas › Unidade.*
     - Pesquisa, estatística e relatório
     - sim
     - Geral
   * - SEI
     - ``inspecao_administrativa_gerar``
     - Gera a inspeção administrativa.

       *Tela: Inspeção Administrativa. Menu: Inspeção Administrativa.*
     - Pesquisa, estatística e relatório
     - sim
     - Geral
   * - SEI
     - ``pesquisa_cadastrar``
     - Cadastra uma nova pesquisa salva.

       *Tela: Salvar Pesquisa.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``assunto_cadastrar``
     - Cadastra um novo assunto da tabela de classificação.

       *Tela: Novo Assunto.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``assunto_proxy_cadastrar``
     - Cadastra uma nova pesquisa de assunto por palavra.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``observacao_cadastrar``
     - Cadastra uma nova observação da unidade sobre o protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``participante_cadastrar``
     - Cadastra um novo interessado de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_atribuicao_cadastrar``
     - Atribuir processo a usuário.

       *Tela: Atribuir Processo.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_duplicar``
     - Cria um processo novo copiando dados e documentos de outro.

       *Tela: Duplicar Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_gerar``
     - Iniciar processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_gerar_relacionado``
     - Inicia um processo já relacionado a outro.

       *Tela: Iniciar Processo.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_upload_anexo``
     - Envia anexo ao iniciar processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``protocolo_gerar``
     - Gera o número de protocolo de processo ou documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_assunto_cadastrar``
     - Cadastra um novo assunto de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_atributo_cadastrar``
     - Cadastra um novo valor de campo de formulário em protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_dominio_cadastrar``
     - Pelo nome: cadastra um novo valor de lista em protocolo.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``rel_protocolo_protocolo_cadastrar``
     - Cadastra uma nova associação entre protocolos (documento no processo, anexação ou relacionamento).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_unidade_cadastrar``
     - Pelo nome: cadastra um novo vínculo entre protocolo e unidade.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``tabela_assuntos_cadastrar``
     - Cadastra uma nova tabela de assuntos.

       *Tela: Nova Tabela de Assuntos.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_prioridade_cadastrar``
     - Cadastra um novo tipo de prioridade.

       *Tela: Novo Tipo de Prioridade. Menu: Administração › Tipos de Prioridade › Novo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_procedimento_cadastrar``
     - Cadastra um novo tipo de processo.

       *Tela: Novo Tipo de Processo. Menu: Administração › Tipos de Processo › Novo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_procedimento_escolha_cadastrar``
     - Cadastra um novo tipo de processo escolhido pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``publicacao_gerar_relacionada``
     - Registra publicação relacionada a documento já publicado.

       *Tela: Alterar Registro de Documento Externo.*
     - Publicação e imprensa
     - sim
     - 
   * - SEI
     - ``secao_imprensa_nacional_cadastrar``
     - Cadastra uma nova seção de veículo da Imprensa Nacional.

       *Tela: Nova Seção do Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_imprensa_nacional_cadastrar``
     - Cadastra um novo veículo da Imprensa Nacional.

       *Tela: Novo Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_publicacao_cadastrar``
     - Cadastra um novo veículo de publicação.

       *Tela: Novo Veículo de Publicação. Menu: Administração › Veículos de Publicação › Novo.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SIP
     - ``item_menu_cadastrar``
     - Cadastra um novo item de menu.

       *Tela: Adicionar Item de Menu.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``menu_cadastrar``
     - Cadastra um novo menu.

       *Tela: Novo Menu. Menu: Menus › Novo.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``recurso_cadastrar``
     - Cadastra um novo recurso (ação de sistema controlada por permissão).

       *Tela: Novo Recurso. Menu: Recursos › Novo.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``recurso_gerar``
     - Gera os recursos padrão (cadastrar, alterar, listar...) de uma entidade.

       *Tela: Gerar Recursos Padrão PHP. Menu: Recursos › Gerar Padrão PHP.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_cadastrar``
     - Cadastra um novo sistema.

       *Tela: Novo Sistema. Menu: Sistemas › Novo.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_clonar``
     - Cria um sistema a partir de outro, com recursos, perfis e menus.

       *Tela: Clonar Sistema. Menu: Sistemas › Clonar.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_gerar_chave_acesso``
     - Gera a chave de acesso de um sistema.

       *Tela: Geração de Chave de Acesso.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_importar``
     - Importa recursos, perfis e menus de outro sistema.

       *Tela: Importar Sistema. Menu: Sistemas › Importar.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_upload``
     - Envia o logotipo de um sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - não
     - 
   * - SEI
     - ``alerta_cadastrar``
     - Cadastra um novo alerta.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andam_plano_trab_cadastrar``
     - Cadastra um novo atributo de andamento de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andamento_cadastrar``
     - Cadastra um novo atributo de andamento (detalhe gravado no histórico).

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_cadastrar``
     - Cadastra um novo campo de formulário.

       *Tela: Novo Campo.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``atributo_instalacao_cadastrar``
     - Cadastra um novo atributo de andamento de instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``aviso_cadastrar``
     - Cadastra um novo aviso exibido aos usuários.

       *Tela: Novo Aviso.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``aviso_upload``
     - Envia a imagem de um aviso.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``campo_pesquisa_cadastrar``
     - Cadastra um novo campo de pesquisa salva.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``categoria_cadastrar``
     - Cadastra uma nova categoria de contato.

       *Tela: Nova Categoria. Menu: Contatos › Categorias › Nova.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_cadastrar``
     - Cadastra um novo conjunto de estilos do editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_item_cadastrar``
     - Cadastra um novo item de conjunto de estilos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_cadastrar``
     - Cadastra um novo valor de lista de campo de formulário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``feriado_cadastrar``
     - Cadastra um novo feriado.

       *Tela: Novo Feriado.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_cadastrar``
     - Cadastra um novo grupo de e-mail da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_institucional_cadastrar``
     - Cadastra um novo grupo de e-mail institucional.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › E-Mail › Novo.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_protocolo_modelo_cadastrar``
     - Cadastra um novo grupo de favoritos.

       *Tela: Novo Grupo de Favorito.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_serie_cadastrar``
     - Cadastra um novo grupo de tipos de documento.

       *Tela: Novo Grupo de Tipos de Documento. Menu: Administração › Tipos de Documento › Grupos › Novo.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``imagem_formato_cadastrar``
     - Cadastra um novo formato de imagem permitido.

       *Tela: Novo Formato de Imagem Permitido. Menu: Administração › Editor › Formatos de Imagem Permitidos › Novo.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``mapeamento_assunto_cadastrar``
     - Cadastra um novo mapeamento entre assuntos de tabelas diferentes.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``rel_acesso_ext_protocolo_cadastrar``
     - Cadastra um novo vínculo entre acesso externo e protocolo liberado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_acesso_ext_serie_cadastrar``
     - Cadastra um novo vínculo entre acesso externo e tipo de documento liberado para peticionar.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_assinante_unidade_cadastrar``
     - Cadastra um novo vínculo entre assinatura de unidade e unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_aviso_orgao_cadastrar``
     - Cadastra um novo vínculo entre aviso e órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_base_conhec_tipo_proced_cadastrar``
     - Cadastra um novo vínculo entre base de conhecimento e tipo de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_orgao_cadastrar``
     - Cadastra um novo órgão de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_serie_cadastrar``
     - Cadastra um novo tipo de documento de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_tipo_proc_cadastrar``
     - Cadastra um novo tipo de processo de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_unidade_cadastrar``
     - Cadastra uma nova unidade de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_contato_cadastrar``
     - Cadastra um novo contato em grupo de contatos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_fed_orgao_fed_cadastrar``
     - Cadastra um novo órgão em grupo do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_unidade_unidade_cadastrar``
     - Cadastra uma nova unidade em grupo de unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_documento_cadastrar``
     - Cadastra um novo documento vinculado a item de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_serie_cadastrar``
     - Cadastra um novo tipo de documento de item de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_unidade_cadastrar``
     - Cadastra uma nova unidade de item de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_orgao_pesquisa_cadastrar``
     - Cadastra um novo órgão liberado na pesquisa de outro órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_mod_cj_estilos_item_cadastrar``
     - Cadastra um novo item de conjunto de estilos em seção de modelo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_modelo_estilo_cadastrar``
     - Cadastra um novo estilo permitido em seção de modelo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_assunto_cadastrar``
     - Cadastra um novo assunto sugerido para tipo de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_plano_trabalho_cadastrar``
     - Cadastra um novo tipo de documento de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_veiculo_publicacao_cadastrar``
     - Cadastra um novo veículo de publicação de tipo de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_sinalizacao_fed_unidade_cadastrar``
     - Pelo nome: cadastra uma nova sinalização do SEI Federação por unidade.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_situacao_unidade_cadastrar``
     - Cadastra uma nova unidade de ponto de controle.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_tipo_procedimento_assunto_cadastrar``
     - Cadastra um novo assunto sugerido para tipo de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_acomp_cadastrar``
     - Cadastra um novo usuário em grupo de acompanhamento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_marcador_cadastrar``
     - Cadastra um novo marcador do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_prioridade_cadastrar``
     - Cadastra um novo tipo de prioridade do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_proced_cadastrar``
     - Cadastra um novo tipo de processo do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_usuario_unidade_cadastrar``
     - Cadastra um novo usuário de atribuição preferido na unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``responder_formulario``
     - Responde por correspondência eletrônica (e-mail) um formulário do processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``responder_formulario_corregedoria``
     - Pelo nome: responde o formulário de corregedoria.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``situacao_cadastrar``
     - Cadastra um novo ponto de controle.

       *Tela: Novo Ponto de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``tipo_proced_restricao_cadastrar``
     - Cadastra uma nova restrição de tipo de processo por órgão ou unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``email_unidade_cadastrar``
     - Cadastra um novo e-mail da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_cadastrar``
     - Cadastra um novo grupo de unidades da unidade (envio).

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_institucional_cadastrar``
     - Cadastra um novo grupo de unidades institucional.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Envio › Novo.*
     - Usuário, unidade e órgão
     - não
     - Geral
   * - SEI
     - ``orgao_historico_cadastrar``
     - Cadastra um novo histórico de sigla e descrição do órgão.

       *Tela: Novo Histórico do Órgão.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``orgao_upload``
     - Envia o logotipo do órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``rel_unidade_serie_unidade_cadastrar``
     - Pelo nome: cadastra um novo vínculo entre unidade e tipo de documento (legado).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``rel_unidade_tipo_contato_cadastrar``
     - Cadastra um novo tipo de contato liberado para unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_cadastrar``
     - Cadastra uma nova unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_historico_cadastrar``
     - Cadastra um novo histórico de sigla e descrição da unidade.

       *Tela: Novo Histórico da Unidade.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_publicacao_cadastrar``
     - Cadastra uma nova unidade autorizada a publicar.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``usuario_cadastrar``
     - Cadastra um novo usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_sistema_cadastrar``
     - Cadastra um novo usuário de sistema (integração por serviço).

       *Tela: Novo Sistema. Menu: Administração › Sistemas › Novo.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SIP
     - ``hierarquia_cadastrar``
     - Cadastra uma nova hierarquia de unidades.

       *Tela: Nova Hierarquia. Menu: Hierarquias › Nova.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``hierarquia_clonar``
     - Cria uma hierarquia de unidades a partir de outra.

       *Tela: Clonar Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``orgao_cadastrar``
     - Cadastra um novo órgão.

       *Tela: Novo Órgão. Menu: Órgãos › Novo.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``rel_hierarquia_unidade_cadastrar``
     - Cadastra uma nova unidade na hierarquia.

       *Tela: Adicionar Unidade na Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``unidade_cadastrar``
     - Cadastra uma nova unidade.

       *Tela: Nova Unidade. Menu: Unidades › Nova.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_cadastrar``
     - Cadastra um novo usuário.

       *Tela: Novo Usuário. Menu: Usuários › Novo.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_historico_cadastrar``
     - Cadastra um novo histórico de operações sobre usuário (bloqueio, 2FA).

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 

Excluir
-------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``acesso_externo_excluir``
     - Exclui um acesso externo a processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``termo_uso_excluir``
     - Exclui um termo de uso do usuário externo.

       *Tela: Termos de Uso.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``usuario_externo_excluir``
     - Exclui um usuário externo.

       *Tela: Usuários Externos.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``acompanhamento_excluir``
     - Exclui um acompanhamento especial.

       *Tela: Acompanhamento Especial.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``andamento_instalacao_excluir``
     - Exclui um andamento de instalação do SEI Federação.

       *Tela: Histórico da Instalação.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_marcador_excluir``
     - Exclui um marcador aplicado a processo.

       *Tela: Histórico de Marcadores do Processo.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_marcador_remover``
     - Retira um marcador de um processo.

       *Tela: Remoção de Marcador.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_plano_trabalho_excluir``
     - Exclui um andamento de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``anotacao_excluir``
     - Exclui uma anotação de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``atividade_excluir``
     - Exclui um andamento de processo (atividade na unidade).

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``comentario_excluir``
     - Exclui um comentário de processo.

       *Tela: Comentários.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``controle_prazo_excluir``
     - Exclui um controle de prazo.

       *Tela: Controles de Prazos.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``etapa_trabalho_excluir``
     - Exclui uma etapa de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``grupo_acompanhamento_excluir``
     - Exclui um grupo de acompanhamento especial.

       *Tela: Grupos de Acompanhamento.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_excluir``
     - Exclui um item de etapa de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``marcador_excluir``
     - Exclui um marcador.

       *Tela: Marcadores.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_excluir``
     - Exclui um plano de trabalho.

       *Tela: Planos de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``reabertura_programada_excluir``
     - Exclui uma reabertura programada.

       *Tela: Reaberturas Programadas.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``retorno_programado_excluir``
     - Exclui um retorno programado.

       *Tela: Retorno Programado.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``assinante_excluir``
     - Exclui uma assinatura de unidade (cargo e função para assinar).

       *Tela: Assinaturas das Unidades.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``assinatura_excluir``
     - Exclui uma assinatura de documento.

       *Tela: Assinaturas.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``cargo_excluir``
     - Exclui um cargo.

       *Tela: Cargos.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``auditoria_protocolo_excluir``
     - Exclui um registro temporário de visualização de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SIP
     - ``infra_regra_auditoria_excluir``
     - Exclui uma regra de auditoria replicada do SIP.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``infra_regra_auditoria_recurso_excluir``
     - Exclui um recurso de regra de auditoria replicada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``regra_auditoria_excluir``
     - Exclui uma regra de auditoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - Geral
   * - SIP
     - ``rel_regra_auditoria_recurso_excluir``
     - Exclui um recurso de regra de auditoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - 
   * - SEI
     - ``base_conhecimento_excluir``
     - Exclui um procedimento da base de conhecimento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - sim
     - Geral
   * - SEI
     - ``bloco_excluir``
     - Exclui um bloco.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``grupo_bloco_excluir``
     - Exclui um grupo de blocos.

       *Tela: Grupos de Blocos.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``rel_bloco_protocolo_excluir``
     - Exclui um protocolo incluído em bloco.

       *Tela: Documentos em Bloco.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_unidade_excluir``
     - Exclui um vínculo entre bloco e unidade (disponibilização).

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_bloco_excluir``
     - Exclui um usuário em grupo de blocos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``cidade_excluir``
     - Exclui uma cidade.

       *Tela: Cidades.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``contato_excluir``
     - Exclui um contato.

       *Tela: Contatos.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``contato_excluir_temporario``
     - Exclui contatos temporários pelo relatório de contatos temporários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``grupo_contato_excluir``
     - Exclui um grupo de contatos da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_institucional_excluir``
     - Exclui um grupo de contatos institucional.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - Geral
   * - SEI
     - ``pais_excluir``
     - Exclui um país.

       *Tela: Países.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``tipo_contato_excluir``
     - Exclui um tipo de contato.

       *Tela: Tipos de Contato.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``titulo_excluir``
     - Exclui um título (de contato).

       *Tela: Títulos.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tratamento_excluir``
     - Exclui um tratamento (forma de tratamento do contato).

       *Tela: Tratamentos.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``uf_excluir``
     - Exclui um estado (UF).

       *Tela: Estados.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``vocativo_excluir``
     - Exclui um vocativo.

       *Tela: Vocativos.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``acesso_excluir``
     - Exclui um registro de acesso a protocolo restrito ou sigiloso (credencial ou controle interno).

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``acesso_federacao_excluir``
     - Exclui um acesso concedido pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``hipotese_legal_excluir``
     - Exclui uma hipótese legal de restrição de acesso.

       *Tela: Hipóteses Legais.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``nivel_acesso_permitido_excluir``
     - Exclui um nível de acesso permitido para tipo de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``anexo_excluir``
     - Exclui um arquivo anexo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_excluir``
     - Excluir documento.

       *Tela: Excluir Documento.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``documento_geracao_excluir``
     - Exclui um registro de geração de documento (modelo ou texto padrão usado).

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_remover_anexo``
     - Remove o arquivo anexado a um documento externo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``estilo_excluir``
     - Exclui um estilo de formatação do editor.

       *Tela: Estilos.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``modelo_excluir``
     - Exclui um modelo de documento (editor).

       *Tela: Modelos.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``novidade_excluir``
     - Exclui uma novidade (aviso de versão exibido aos usuários).

       *Tela: Novidades.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``numeracao_excluir``
     - Exclui uma numeração de documentos.

       *Tela: Numerações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``protocolo_modelo_excluir``
     - Exclui um favorito (protocolo marcado como modelo).

       *Tela: Favoritos.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``secao_documento_excluir``
     - Exclui uma seção do texto de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``secao_modelo_excluir``
     - Exclui uma seção de modelo de documento.

       *Tela: Seções.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_escolha_excluir``
     - Exclui um tipo de documento escolhido pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_excluir``
     - Exclui um tipo de documento.

       *Tela: Tipos de Documento.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_publicacao_excluir``
     - Exclui um tipo de documento publicável no órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``serie_restricao_excluir``
     - Exclui uma restrição de tipo de documento por órgão ou unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``texto_padrao_interno_excluir``
     - Exclui um texto padrão da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_conferencia_excluir``
     - Exclui um tipo de conferência de documento digitalizado.

       *Tela: Tipos de Conferência.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_formulario_excluir``
     - Exclui um tipo de formulário.

       *Tela: Tipos de Formulários.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``versao_secao_documento_excluir``
     - Exclui uma versão de seção de documento (o texto salvo a cada edição).

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``email_utilizado_excluir``
     - Exclui um e-mail já usado pela unidade (sugestão no envio).

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - sim
     - Geral
   * - SEI
     - ``acao_federacao_excluir``
     - Exclui uma ação do SEI Federação (pedido trocado entre instalações).

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``grupo_federacao_excluir``
     - Exclui um grupo de órgãos do SEI Federação da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``grupo_federacao_institucional_excluir``
     - Exclui um grupo de órgãos do SEI Federação institucional.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - não
     - Geral
   * - SEI
     - ``instalacao_federacao_excluir``
     - Exclui uma instalação do SEI Federação.

       *Tela: Instalações do SEI Federação.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``orgao_federacao_excluir``
     - Exclui um órgão de outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``protocolo_federacao_excluir``
     - Exclui um protocolo compartilhado pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``sinalizacao_federacao_excluir``
     - Exclui uma sinalização de processo recebido pelo SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_excluir``
     - Exclui uma unidade de outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_excluir``
     - Exclui um usuário de outra instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``arquivamento_excluir``
     - Exclui um arquivamento de documento.

       *Tela: Arquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivo_extensao_excluir``
     - Exclui uma extensão de arquivo permitida.

       *Tela: Extensões de Arquivos Permitidas.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``avaliacao_documental_excluir``
     - Exclui uma avaliação documental.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_conteudo_excluir``
     - Exclui um processo incluído em edital de eliminação.

       *Tela: Processos do Edital de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``edital_eliminacao_erro_excluir``
     - Exclui um erro na eliminação de processo do edital.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_excluir``
     - Exclui um edital de eliminação.

       *Tela: Editais de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``lixeira_excluir``
     - Exclui um documento na lixeira (excluído, ainda recuperável).

       *Tela: Lixeira.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``localizador_excluir``
     - Exclui um localizador (caixa ou pasta de arquivo).

       *Tela: Localizadores.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``lugar_localizador_excluir``
     - Exclui um lugar de localizador.

       *Tela: Lugares de Localizadores.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``revisao_avaliacao_excluir``
     - Exclui uma revisão de avaliação documental.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``tipo_localizador_excluir``
     - Exclui um tipo de localizador.

       *Tela: Tipos de Localizadores.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``tipo_suporte_excluir``
     - Exclui um tipo de suporte (meio físico).

       *Tela: Tipos de Suporte.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``andamento_situacao_excluir``
     - Exclui um andamento de ponto de controle.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``controle_interno_excluir``
     - Exclui um critério de controle interno.

       *Tela: Critérios de Controle Interno.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``feed_excluir``
     - Exclui um item pendente de indexação na pesquisa.

       *Tela: Feeds.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``indexacao_base_conhecimento_excluir``
     - Pelo nome: exclui uma indexação de base de conhecimento na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_protocolo_excluir``
     - Pelo nome: exclui uma indexação de protocolo na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_publicacao_excluir``
     - Pelo nome: exclui uma indexação de publicação na pesquisa (Solr).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_excluir``
     - Exclui um agendamento de tarefa.

       *Tela: Agendamentos de Tarefas.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_cache_excluir``
     - Exclui um item do cache do sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_sessao_excluir``
     - Exclui um atributo de sessão do usuário.

       *Tela: Atributos de Sessão.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_editor_comentario_excluir``
     - Exclui um comentário no texto do editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_erro_php_excluir``
     - Exclui um erro de PHP registrado.

       *Tela: Erros do PHP.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_log_excluir``
     - Exclui um registro de log do sistema.

       *Tela: Logs.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_parametro_excluir``
     - Exclui um parâmetro do sistema.

       *Tela: Parâmetros.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_sequencia_excluir``
     - Exclui uma sequência numérica do banco.

       *Tela: Sequências.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``monitoramento_servico_excluir``
     - Exclui um registro de chamada a serviço de integração.

       *Tela: Monitoramento de Serviços.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``operacao_servico_excluir``
     - Exclui uma operação liberada a serviço de integração.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``parametro_acao_federacao_excluir``
     - Exclui um parâmetro de ação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``replicacao_federacao_excluir``
     - Exclui uma replicação para o SEI Federação.

       *Tela: Replicações para o SEI Federação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``servico_excluir``
     - Exclui um serviço de integração (web service).

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``infra_agendamento_tarefa_excluir``
     - Exclui um agendamento de tarefa.

       *Tela: Agendamentos de Tarefas.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_atributo_cache_excluir``
     - Exclui um item do cache do sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_erro_php_excluir``
     - Exclui um erro de PHP registrado.

       *Tela: Erros do PHP.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_log_excluir``
     - Exclui um registro de log do sistema.

       *Tela: Logs.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_parametro_excluir``
     - Exclui um parâmetro do sistema.

       *Tela: Parâmetros.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_sequencia_excluir``
     - Exclui uma sequência numérica do banco.

       *Tela: Sequências.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``rel_grupo_perfil_perfil_excluir``
     - Exclui um perfil em grupo de perfis.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_orgao_autenticacao_excluir``
     - Exclui um servidor de autenticação de órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``rel_sistema_servico_sso_excluir``
     - Exclui um serviço de login único liberado para sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servico_sso_excluir``
     - Exclui um serviço de login único (SSO).

       *Tela: Serviços de Login Único  (Single Sign-On).*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``servidor_autenticacao_excluir``
     - Exclui um servidor de autenticação (LDAP ou AD).

       *Tela: Servidores de Autenticação.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``tipo_permissao_excluir``
     - Exclui um tipo de permissão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``codigo_acesso_excluir``
     - Exclui uma habilitação de autenticação em dois fatores.

       *Tela: Habilitações de Autenticação em 2 Fatores (2FA).*
     - Login, sessão e senha
     - sim
     - Geral
   * - SIP
     - ``login_remover``
     - Remove registros de login antigos (rotina de limpeza do histórico de acessos).

       *Sem tela própria: conferido dentro de outras operações.*
     - Login, sessão e senha
     - sim
     - Geral
   * - SEI
     - ``solicitacao_ouvidoria_excluir``
     - Exclui uma solicitação de ouvidoria.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - sim
     - Geral
   * - SIP
     - ``administrador_sistema_excluir``
     - Exclui um administrador de sistema.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``coordenador_perfil_excluir``
     - Exclui um coordenador de perfil.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``coordenador_unidade_excluir``
     - Exclui um coordenador de unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``grupo_perfil_excluir``
     - Exclui um grupo de perfis.

       *Tela: Grupos de Perfis.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_excluir``
     - Exclui um perfil.

       *Tela: Perfis.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``permissao_excluir``
     - Exclui uma permissão (perfil dado a usuário numa unidade).

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``rel_perfil_item_menu_excluir``
     - Exclui um item de menu de perfil.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``rel_perfil_recurso_excluir``
     - Exclui um recurso de perfil.

       *Sem tela própria: conferido dentro de outras operações.*
     - Permissões e perfis
     - sim
     - 
   * - SEI
     - ``estatisticas_excluir``
     - Exclui um dado de estatística.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``pesquisa_excluir``
     - Exclui uma pesquisa salva.

       *Tela: Pesquisas.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``assunto_excluir``
     - Exclui um assunto da tabela de classificação.

       *Tela: Assuntos.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``assunto_proxy_excluir``
     - Exclui uma pesquisa de assunto por palavra.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``observacao_excluir``
     - Exclui uma observação da unidade sobre o protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``participante_excluir``
     - Exclui um interessado de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_excluir``
     - Excluir processo.

       *Tela: Excluir Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_excluir_relacionamento``
     - Exclui o relacionamento entre dois processos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_remover_anexo``
     - Pelo nome: remove anexo de processo.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``protocolo_excluir``
     - Exclui um protocolo (processo ou documento).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_assunto_excluir``
     - Exclui um assunto de protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_atributo_excluir``
     - Exclui um valor de campo de formulário em protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_dominio_excluir``
     - Pelo nome: exclui um valor de lista em protocolo.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``rel_protocolo_protocolo_excluir``
     - Exclui uma associação entre protocolos (documento no processo, anexação ou relacionamento).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_unidade_excluir``
     - Pelo nome: exclui um vínculo entre protocolo e unidade.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``tabela_assuntos_excluir``
     - Exclui uma tabela de assuntos.

       *Tela: Tabelas de Assuntos.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_prioridade_excluir``
     - Exclui um tipo de prioridade.

       *Tela: Tipos de Prioridade.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_procedimento_escolha_excluir``
     - Exclui um tipo de processo escolhido pela unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tipo_procedimento_excluir``
     - Exclui um tipo de processo.

       *Tela: Tipos de Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``secao_imprensa_nacional_excluir``
     - Exclui uma seção de veículo da Imprensa Nacional.

       *Tela: Seções do Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_imprensa_nacional_excluir``
     - Exclui um veículo da Imprensa Nacional.

       *Tela: Veículos da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_publicacao_excluir``
     - Exclui um veículo de publicação.

       *Tela: Veículos de Publicação.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SIP
     - ``item_menu_excluir``
     - Exclui um item de menu.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``menu_excluir``
     - Exclui um menu.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``recurso_excluir``
     - Exclui um recurso (ação de sistema controlada por permissão).

       *Tela: Recursos.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_excluir``
     - Exclui um sistema.

       *Tela: Sistemas.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SEI
     - ``alerta_excluir``
     - Exclui um alerta.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andam_plano_trab_excluir``
     - Exclui um atributo de andamento de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_andamento_excluir``
     - Exclui um atributo de andamento (detalhe gravado no histórico).

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_excluir``
     - Exclui um campo de formulário.

       *Tela: Campos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``atributo_instalacao_excluir``
     - Exclui um atributo de andamento de instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``aviso_excluir``
     - Exclui um aviso exibido aos usuários.

       *Tela: Avisos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``campo_pesquisa_excluir``
     - Exclui um campo de pesquisa salva.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``categoria_excluir``
     - Exclui uma categoria de contato.

       *Tela: Categorias.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_excluir``
     - Exclui um valor de lista de campo de formulário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``feriado_excluir``
     - Exclui um feriado.

       *Tela: Feriados.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_excluir``
     - Exclui um grupo de e-mail da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_institucional_excluir``
     - Exclui um grupo de e-mail institucional.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_protocolo_modelo_excluir``
     - Exclui um grupo de favoritos.

       *Tela: Grupos de Favoritos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_serie_excluir``
     - Exclui um grupo de tipos de documento.

       *Tela: Grupos de Tipos de Documento.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``imagem_formato_excluir``
     - Exclui um formato de imagem permitido.

       *Tela: Formatos de Imagem Permitidos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``mapeamento_assunto_excluir``
     - Exclui um mapeamento entre assuntos de tabelas diferentes.

       *Tela: Mapeamentos de Assuntos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``rel_acesso_ext_protocolo_excluir``
     - Exclui um vínculo entre acesso externo e protocolo liberado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_acesso_ext_serie_excluir``
     - Exclui um vínculo entre acesso externo e tipo de documento liberado para peticionar.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_assinante_unidade_excluir``
     - Exclui um vínculo entre assinatura de unidade e unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_aviso_orgao_excluir``
     - Exclui um vínculo entre aviso e órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_base_conhec_tipo_proced_excluir``
     - Exclui um vínculo entre base de conhecimento e tipo de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_orgao_excluir``
     - Exclui um órgão de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_serie_excluir``
     - Exclui um tipo de documento de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_tipo_proc_excluir``
     - Exclui um tipo de processo de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_controle_interno_unidade_excluir``
     - Exclui uma unidade de critério de controle interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_contato_excluir``
     - Exclui um contato em grupo de contatos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_fed_orgao_fed_excluir``
     - Exclui um órgão em grupo do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_unidade_unidade_excluir``
     - Exclui uma unidade em grupo de unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_documento_excluir``
     - Exclui um documento vinculado a item de etapa.

       *Tela: Documentos da Unidade.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_serie_excluir``
     - Exclui um tipo de documento de item de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_item_etapa_unidade_excluir``
     - Exclui uma unidade de item de etapa.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_orgao_pesquisa_excluir``
     - Exclui um órgão liberado na pesquisa de outro órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_mod_cj_estilos_item_excluir``
     - Exclui um item de conjunto de estilos em seção de modelo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_modelo_estilo_excluir``
     - Exclui um estilo permitido em seção de modelo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_assunto_excluir``
     - Exclui um assunto sugerido para tipo de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_plano_trabalho_excluir``
     - Exclui um tipo de documento de plano de trabalho.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_veiculo_publicacao_excluir``
     - Exclui um veículo de publicação de tipo de documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_sinalizacao_fed_unidade_excluir``
     - Pelo nome: exclui uma sinalização do SEI Federação por unidade.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_situacao_unidade_excluir``
     - Exclui uma unidade de ponto de controle.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_tipo_procedimento_assunto_excluir``
     - Exclui um assunto sugerido para tipo de processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_acomp_excluir``
     - Exclui um usuário em grupo de acompanhamento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_marcador_excluir``
     - Exclui um marcador do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_prioridade_excluir``
     - Exclui um tipo de prioridade do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_proced_excluir``
     - Exclui um tipo de processo do usuário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_usuario_unidade_excluir``
     - Exclui um usuário de atribuição preferido na unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``situacao_excluir``
     - Exclui um ponto de controle.

       *Tela: Pontos de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``tipo_proced_restricao_excluir``
     - Exclui uma restrição de tipo de processo por órgão ou unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``email_unidade_excluir``
     - Exclui um e-mail da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_excluir``
     - Exclui um grupo de unidades da unidade (envio).

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_institucional_excluir``
     - Exclui um grupo de unidades institucional.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - Geral
   * - SEI
     - ``orgao_historico_excluir``
     - Exclui um histórico de sigla e descrição do órgão.

       *Tela: Histórico do Órgão.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``rel_unidade_tipo_contato_excluir``
     - Exclui um tipo de contato liberado para unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``unidade_excluir``
     - Exclui uma unidade.

       *Tela: Unidades.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_historico_excluir``
     - Exclui um histórico de sigla e descrição da unidade.

       *Tela: Histórico da Unidade.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_publicacao_excluir``
     - Exclui uma unidade autorizada a publicar.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SEI
     - ``usuario_excluir``
     - Exclui um usuário.

       *Tela: Usuários.*
     - Usuário, unidade e órgão
     - não
     - Geral
   * - SEI
     - ``usuario_sistema_excluir``
     - Exclui um usuário de sistema (integração por serviço).

       *Tela: Sistemas.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SIP
     - ``hierarquia_excluir``
     - Exclui uma hierarquia de unidades.

       *Tela: Hierarquias.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``orgao_excluir``
     - Exclui um órgão.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``rel_hierarquia_unidade_excluir``
     - Exclui uma unidade na hierarquia.

       *Tela: Montar Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``unidade_excluir``
     - Exclui uma unidade.

       *Tela: Unidades.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_excluir``
     - Exclui um usuário.

       *Tela: Usuários.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_historico_excluir``
     - Exclui um histórico de operações sobre usuário (bloqueio, 2FA).

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - 

Alterar
-------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``termo_uso_alterar``
     - Altera um termo de uso do usuário externo já cadastrado.

       *Tela: Alterar Termo de Uso.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``usuario_externo_alterar``
     - Altera um usuário externo já cadastrado.

       *Tela: Alterar Usuário Externo.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``usuario_externo_gov_br_alterar``
     - Altera um vínculo de usuário externo com a conta gov.br já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``acompanhamento_alterar``
     - Altera um acompanhamento especial já cadastrado.

       *Tela: Acompanhamento Especial.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``acompanhamento_alterar_grupo``
     - Muda o grupo de vários acompanhamentos especiais de uma vez.

       *Tela: Alterar Grupo dos Acompanhamentos Especiais.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``andamento_marcador_alterar``
     - Altera um marcador aplicado a processo já cadastrado.

       *Tela: Alterar Texto do Marcador.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``anotacao_alterar``
     - Altera uma anotação de processo já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``atividade_alterar``
     - Altera um andamento de processo (atividade na unidade) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``comentario_alterar``
     - Altera um comentário de processo já cadastrado.

       *Tela: Alterar Comentário.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``controle_prazo_alterar``
     - Altera um controle de prazo já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``controle_prazo_definir``
     - Define controle de prazo para um processo.

       *Tela: Definir Controle de Prazo.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``etapa_trabalho_alterar``
     - Altera uma etapa de plano de trabalho já cadastrada.

       *Tela: Alterar Etapa de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``grupo_acompanhamento_alterar``
     - Altera um grupo de acompanhamento especial já cadastrado.

       *Tela: Alterar Grupo de Acompanhamento.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_alterar``
     - Altera um item de etapa de plano de trabalho já cadastrado.

       *Tela: Alterar Item da Etapa.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_atualizar_andamento``
     - Atualiza o andamento de um item de etapa do plano de trabalho.

       *Tela: Atualizar Item da Etapa.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``marcador_alterar``
     - Altera um marcador já cadastrado.

       *Tela: Alterar Marcador.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_alterar``
     - Altera um plano de trabalho já cadastrado.

       *Tela: Alterar Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_configurar``
     - Configura etapas e itens de um plano de trabalho.

       *Tela: Configurar Plano de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - não
     - Geral
   * - SEI
     - ``reabertura_programada_alterar``
     - Altera uma reabertura programada já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``retorno_programado_alterar``
     - Altera um retorno programado já cadastrado.

       *Tela: Alterar Retorno Programado.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``assinante_alterar``
     - Altera uma assinatura de unidade (cargo e função para assinar) já cadastrada.

       *Tela: Alterar Assinatura de Unidade.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``assinatura_alterar``
     - Altera uma assinatura de documento já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - sim
     - 
   * - SEI
     - ``cargo_alterar``
     - Altera um cargo já cadastrado.

       *Tela: Alterar Cargo.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``tarja_assinatura_alterar``
     - Altera uma tarja de assinatura já cadastrada.

       *Tela: Alterar Tarja.*
     - Assinatura
     - sim
     - Geral
   * - SIP
     - ``infra_regra_auditoria_alterar``
     - Altera uma regra de auditoria replicada do SIP já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``regra_auditoria_alterar``
     - Altera uma regra de auditoria já cadastrada.

       *Tela: Alterar Regra de Auditoria.*
     - Auditoria
     - sim
     - Geral
   * - SEI
     - ``base_conhecimento_alterar``
     - Altera um procedimento da base de conhecimento já cadastrado.

       *Tela: Alterar Procedimento.*
     - Base de conhecimento
     - sim
     - Geral
   * - SEI
     - ``base_conhecimento_processar``
     - Pelo nome: processa a gravação de um procedimento da base de conhecimento.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Base de conhecimento
     - não
     - 
   * - SEI
     - ``bloco_alterar``
     - Altera um bloco já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``bloco_alterar_grupo``
     - Muda o grupo de vários blocos de uma vez.

       *Tela: Alterar Grupo de Blocos.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_assinatura_alterar``
     - Altera um bloco de assinatura já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_comentar``
     - Registra comentário em um bloco.

       *Tela: Comentar Bloco.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_escolher``
     - Escolhe o bloco de assinatura em que o documento será incluído.

       *Tela: Incluir em Bloco de Assinatura.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_interno_alterar``
     - Altera um bloco interno já cadastrado.

       *Tela: Alterar Bloco de Assinatura.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_priorizar``
     - Marca blocos de assinatura como prioritários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_reuniao_alterar``
     - Altera um bloco de reunião já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``bloco_revisar``
     - Marca blocos de assinatura como revisados.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``grupo_bloco_alterar``
     - Altera um grupo de blocos já cadastrado.

       *Tela: Alterar Grupo de Bloco.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``rel_bloco_protocolo_alterar``
     - Altera um protocolo incluído em bloco já cadastrado.

       *Tela: Anotações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_bloco_unidade_alterar``
     - Altera um vínculo entre bloco e unidade (disponibilização) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``rel_usuario_grupo_bloco_configurar``
     - Escolhe os grupos de blocos que o usuário vê.

       *Tela: Grupos de Blocos Selecionados.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``cidade_alterar``
     - Altera uma cidade já cadastrada.

       *Tela: Alterar Cidade.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``contato_alterar``
     - Altera um contato já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``contato_alterar_temporario``
     - Altera um contato temporário (cadastrado durante o trabalho, ainda não validado).

       *Tela: Alterar Contato.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_definir``
     - Pelo nome: define o contato associado a um usuário ou unidade.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_substituir_temporario``
     - Substitui um contato temporário por um contato definitivo nos protocolos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_alterar``
     - Altera um grupo de contatos da unidade já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_institucional_alterar``
     - Altera um grupo de contatos institucional já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - Geral
   * - SEI
     - ``pais_alterar``
     - Altera um país já cadastrado.

       *Tela: Alterar País.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``tipo_contato_alterar``
     - Altera um tipo de contato já cadastrado.

       *Tela: Alterar Tipo de Contato.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``titulo_alterar``
     - Altera um título (de contato) já cadastrado.

       *Tela: Alterar Título.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tratamento_alterar``
     - Altera um tratamento (forma de tratamento do contato) já cadastrado.

       *Tela: Alterar Tratamento.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``uf_alterar``
     - Altera um estado (UF) já cadastrado.

       *Tela: Alterar Estado.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``vocativo_alterar``
     - Altera um vocativo já cadastrado.

       *Tela: Alterar Vocativo.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``acesso_federacao_alterar``
     - Pelo nome: altera um acesso concedido pelo SEI Federação já cadastrado.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``hipotese_legal_alterar``
     - Altera uma hipótese legal de restrição de acesso já cadastrada.

       *Tela: Alterar Hipótese Legal.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``documento_alterar``
     - Alterar dados de documento interno.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``documento_alterar_recebido``
     - Alterar dados de documento externo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``documento_escolher_tipo``
     - Abre a escolha do tipo de documento ao incluir documento.

       *Tela: Gerar Documento.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_geracao_alterar``
     - Altera um registro de geração de documento (modelo ou texto padrão usado) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_processar``
     - Pelo nome: processa a gravação de um documento (rotina comum a inclusão e alteração).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_versao_recuperar``
     - Recupera uma versão anterior do texto de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``editor_salvar``
     - Salvar o texto do documento no editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``estilo_alterar``
     - Altera um estilo de formatação do editor já cadastrado.

       *Tela: Alterar Estilo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``formulario_alterar``
     - Altera um formulário preenchido já cadastrado.

       *Tela: Alterar Formulário.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``modelo_alterar``
     - Altera um modelo de documento (editor) já cadastrado.

       *Tela: Alterar Modelo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``novidade_alterar``
     - Altera uma novidade (aviso de versão exibido aos usuários) já cadastrada.

       *Tela: Alterar Novidade.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``numeracao_ajustar``
     - Ajusta o próximo número da numeração de um tipo de documento.

       *Tela: Ajustar Numeração.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``numeracao_alterar``
     - Altera uma numeração de documentos já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``protocolo_modelo_alterar``
     - Altera um favorito (protocolo marcado como modelo) já cadastrado.

       *Tela: Alterar Favorito.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``secao_documento_alterar``
     - Pelo nome: altera uma seção do texto de um documento já cadastrada.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Documento
     - não
     - 
   * - SEI
     - ``secao_modelo_alterar``
     - Altera uma seção de modelo de documento já cadastrada.

       *Tela: Alterar Seção.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_alterar``
     - Altera um tipo de documento já cadastrado.

       *Tela: Alterar Tipo de Documento.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``texto_padrao_interno_alterar``
     - Altera um texto padrão da unidade já cadastrado.

       *Tela: Alterar Texto Padrão Interno.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_conferencia_alterar``
     - Altera um tipo de conferência de documento digitalizado já cadastrado.

       *Tela: Alterar Tipo de Conferência.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_formulario_alterar``
     - Altera um tipo de formulário já cadastrado.

       *Tela: Alterar Tipo de Formulário.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``versao_secao_documento_alterar``
     - Pelo nome: altera uma versão de seção de documento (o texto salvo a cada edição) já cadastrada.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Documento
     - não
     - 
   * - SEI
     - ``acao_federacao_alterar``
     - Altera uma ação do SEI Federação (pedido trocado entre instalações) já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``grupo_federacao_alterar``
     - Altera um grupo de órgãos do SEI Federação da unidade já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``grupo_federacao_institucional_alterar``
     - Altera um grupo de órgãos do SEI Federação institucional já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - não
     - Geral
   * - SEI
     - ``instalacao_federacao_alterar``
     - Altera uma instalação do SEI Federação já cadastrada.

       *Tela: Alterar Endereço da Instalação.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``orgao_federacao_alterar``
     - Altera um órgão de outra instalação do SEI Federação já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``protocolo_federacao_alterar``
     - Altera um protocolo compartilhado pelo SEI Federação já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``sinalizacao_federacao_alterar``
     - Altera uma sinalização de processo recebido pelo SEI Federação já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_alterar``
     - Altera uma unidade de outra instalação do SEI Federação já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_alterar``
     - Altera um usuário de outra instalação do SEI Federação já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``arquivamento_eliminacao_sinalizar``
     - Sinaliza documentos arquivados como aptos a eliminação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_migrar_localizador``
     - Move documentos arquivados para outro localizador.

       *Tela: Migrar Documentos.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``arquivo_extensao_alterar``
     - Altera uma extensão de arquivo permitida já cadastrada.

       *Tela: Alterar Extensão de Arquivo.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``avaliacao_documental_alterar``
     - Altera uma avaliação documental já cadastrada.

       *Tela: Consultar Avaliação Documental.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``cpad_composicao_alterar``
     - Pelo nome: altera um membro da CPAD já cadastrado.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Gestão documental e arquivamento
     - não
     - Gestão Documental
   * - SEI
     - ``edital_eliminacao_alterar``
     - Altera um edital de eliminação já cadastrado.

       *Tela: Alterar Edital de Eliminação.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``lixeira_alterar``
     - Altera um documento na lixeira (excluído, ainda recuperável) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``localizador_alterar``
     - Altera um localizador (caixa ou pasta de arquivo) já cadastrado.

       *Tela: Alterar Localizador.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``lugar_localizador_alterar``
     - Altera um lugar de localizador já cadastrado.

       *Tela: Alterar Lugar de Localizador.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``revisao_avaliacao_alterar``
     - Altera uma revisão de avaliação documental já cadastrada.

       *Tela: Revisão Avaliação.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``tipo_localizador_alterar``
     - Altera um tipo de localizador já cadastrado.

       *Tela: Alterar Tipo de Localizador.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``tipo_suporte_alterar``
     - Altera um tipo de suporte (meio físico) já cadastrado.

       *Tela: Alterar Tipo de Suporte.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``controle_interno_alterar``
     - Altera um critério de controle interno já cadastrado.

       *Tela: Alterar Critério de Controle Interno.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``email_sistema_alterar``
     - Altera um modelo de e-mail do sistema já cadastrado.

       *Tela: Alterar E-mail do Sistema.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``indexacao_base_conhecimento_alterar``
     - Pelo nome: altera uma indexação de base de conhecimento na pesquisa (Solr) já cadastrada.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``indexacao_protocolo_alterar``
     - Pelo nome: altera uma indexação de protocolo na pesquisa (Solr) já cadastrada.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_alterar``
     - Altera um agendamento de tarefa já cadastrado.

       *Tela: Alterar Agendamento.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_executar``
     - Executa um agendamento de tarefa na hora.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_sessao_alterar``
     - Altera um atributo de sessão do usuário já cadastrado.

       *Tela: Alterar Atributo de Sessão.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_editor_comentario_alterar``
     - Altera um comentário no texto do editor já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_editor_comentario_sincronizar``
     - Sincroniza os comentários do texto do editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_parametro_alterar``
     - Altera um parâmetro do sistema já cadastrado.

       *Tela: Alterar Parâmetro.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_sequencia_alterar``
     - Altera uma sequência numérica do banco já cadastrada.

       *Tela: Alterar Sequência.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_trocar_unidade``
     - Troca a unidade em que o usuário está trabalhando.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``operacao_servico_alterar``
     - Altera uma operação liberada a serviço de integração já cadastrada.

       *Tela: Alterar Operação.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``replicacao_federacao_alterar``
     - Altera uma replicação para o SEI Federação já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``servico_alterar``
     - Altera um serviço de integração (web service) já cadastrado.

       *Tela: Alterar Serviço.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``sistema_configurar``
     - Abre a tela Configuração do Sistema SEI, com os parâmetros configuráveis.

       *Sem tela própria: conferido dentro de outras operações. Menu: Infra › Configuração do Sistema.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``tarefa_alterar``
     - Altera um tipo de andamento (texto do histórico) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``email_sistema_alterar``
     - Altera um modelo de e-mail do sistema já cadastrado.

       *Tela: Alterar E-mail do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``infra_agendamento_tarefa_alterar``
     - Altera um agendamento de tarefa já cadastrado.

       *Tela: Alterar Agendamento.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_agendamento_tarefa_executar``
     - Executa um agendamento de tarefa do SIP na hora.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_navegador_configurar``
     - Configura os navegadores aceitos.

       *Tela: Configuração de Navegadores. Menu: Infra › Configuração de Navegadores.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``infra_parametro_alterar``
     - Altera um parâmetro do sistema já cadastrado.

       *Tela: Alterar Parâmetro.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_sequencia_alterar``
     - Altera uma sequência numérica do banco já cadastrada.

       *Tela: Alterar Sequência.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_trocar_unidade``
     - Troca a unidade em que o usuário está trabalhando no SIP.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``rel_sistema_servico_sso_alterar``
     - Altera um serviço de login único liberado para sistema já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``servico_sso_alterar``
     - Altera um serviço de login único (SSO) já cadastrado.

       *Tela: Alterar Serviço SSO.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``servidor_autenticacao_alterar``
     - Altera um servidor de autenticação (LDAP ou AD) já cadastrado.

       *Tela: Alterar Servidor de Autenticação.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``tipo_permissao_alterar``
     - Altera um tipo de permissão já cadastrado.

       *Tela: Alterar Tipo de Permissão.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``solicitacao_ouvidoria_alterar``
     - Altera uma solicitação de ouvidoria já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Ouvidoria
     - sim
     - Geral
   * - SIP
     - ``grupo_perfil_alterar``
     - Altera um grupo de perfis já cadastrado.

       *Tela: Alterar Grupo de Perfil.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_alterar``
     - Altera um perfil já cadastrado.

       *Tela: Alterar Perfil.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_sincronizar``
     - Copia recursos e itens de menu de um perfil de origem para um perfil de destino.

       *Tela: Sincronizar Perfil. Menu: Perfis › Sincronizar.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``permissao_alterar``
     - Altera uma permissão (perfil dado a usuário numa unidade) já cadastrada.

       *Tela: Alterar Permissão.*
     - Permissões e perfis
     - sim
     - Geral
   * - SEI
     - ``painel_controle_configurar``
     - Configura o painel de controle do usuário.

       *Tela: Configurar Painel de Controle.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``pesquisa_alterar``
     - Altera uma pesquisa salva já cadastrada.

       *Tela: Alterar Pesquisa.*
     - Pesquisa, estatística e relatório
     - sim
     - 
   * - SEI
     - ``arvore_ordenar``
     - Muda a ordem dos documentos na árvore do processo.

       *Tela: Ordenar Árvore do Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``assunto_alterar``
     - Altera um assunto da tabela de classificação já cadastrado.

       *Tela: Alterar Assunto.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``assunto_proxy_alterar``
     - Altera uma pesquisa de assunto por palavra já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``observacao_alterar``
     - Altera uma observação da unidade sobre o protocolo já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``participante_alterar``
     - Altera um interessado de protocolo já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_alterar``
     - Alterar dados do processo.

       *Tela: Alterar Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_atribuicao_alterar``
     - Altera uma atribuição de processo a usuário já cadastrada.

       *Tela: Alterar Atribuição.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_atualizar_andamento``
     - Registra um andamento manual no histórico do processo.

       *Tela: Atualizar Andamento.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_escolher_tipo``
     - Abre a escolha do tipo de processo ao iniciar processo.

       *Sem tela própria: conferido dentro de outras operações. Menu: Iniciar Processo.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_escolher_tipo_relacionado``
     - Abre a escolha do tipo ao iniciar processo relacionado.

       *Tela: Iniciar Processo.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_plano_associar``
     - Associa um plano de trabalho ao processo.

       *Tela: Associar Plano de Trabalho.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_vincular``
     - Pelo nome: vincula processos.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``protocolo_alterar``
     - Altera um protocolo (processo ou documento) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_assunto_alterar``
     - Altera um assunto de protocolo já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_atributo_alterar``
     - Altera um valor de campo de formulário em protocolo já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``rel_protocolo_protocolo_alterar``
     - Altera uma associação entre protocolos (documento no processo, anexação ou relacionamento) já cadastrada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``tabela_assuntos_alterar``
     - Altera uma tabela de assuntos já cadastrada.

       *Tela: Alterar Tabela de Assuntos.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_prioridade_alterar``
     - Altera um tipo de prioridade já cadastrado.

       *Tela: Alterar Tipo de Prioridade.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_procedimento_alterar``
     - Altera um tipo de processo já cadastrado.

       *Tela: Alterar Tipo de Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``publicacao_alterar_agendamento``
     - Altera o agendamento de publicação de um documento.

       *Tela: Alterar Agendamento de Publicação.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``secao_imprensa_nacional_alterar``
     - Altera uma seção de veículo da Imprensa Nacional já cadastrada.

       *Tela: Alterar Seção do Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_imprensa_nacional_alterar``
     - Altera um veículo da Imprensa Nacional já cadastrado.

       *Tela: Alterar Veículo da Imprensa Nacional.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_publicacao_alterar``
     - Altera um veículo de publicação já cadastrado.

       *Tela: Alterar Veículo de Publicação.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SIP
     - ``item_menu_alterar``
     - Altera um item de menu já cadastrado.

       *Tela: Alterar Item de Menu.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``menu_alterar``
     - Altera um menu já cadastrado.

       *Tela: Alterar Menu.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``recurso_alterar``
     - Altera um recurso (ação de sistema controlada por permissão) já cadastrado.

       *Tela: Alterar Recurso.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_alterar``
     - Altera um sistema já cadastrado.

       *Tela: Alterar Sistema.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_configurar``
     - Abre a tela Configuração do Sistema SIP, com os parâmetros configuráveis.

       *Sem tela própria: conferido dentro de outras operações. Menu: Infra › Configuração do Sistema.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SEI
     - ``alerta_alterar``
     - Altera um alerta já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``atributo_alterar``
     - Altera um campo de formulário já cadastrado.

       *Tela: Alterar Campo.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``atributo_andamento_alterar``
     - Altera um atributo de andamento (detalhe gravado no histórico) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``aviso_alterar``
     - Altera um aviso exibido aos usuários já cadastrado.

       *Tela: Alterar Aviso.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``campo_pesquisa_alterar``
     - Altera um campo de pesquisa salva já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``categoria_alterar``
     - Altera uma categoria de contato já cadastrada.

       *Tela: Alterar Categoria.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_alterar``
     - Altera um conjunto de estilos do editor já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``conjunto_estilos_item_alterar``
     - Altera um item de conjunto de estilos já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_alterar``
     - Altera um valor de lista de campo de formulário já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``feriado_alterar``
     - Altera um feriado já cadastrado.

       *Tela: Alterar Feriado.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_alterar``
     - Altera um grupo de e-mail da unidade já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_institucional_alterar``
     - Altera um grupo de e-mail institucional já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``grupo_protocolo_modelo_alterar``
     - Altera um grupo de favoritos já cadastrado.

       *Tela: Alterar Grupo de Favorito.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_serie_alterar``
     - Altera um grupo de tipos de documento já cadastrado.

       *Tela: Alterar Grupo de Tipos de Documento.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``imagem_formato_alterar``
     - Altera um formato de imagem permitido já cadastrado.

       *Tela: Alterar Formato de Imagem Permitido.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``indexar``
     - Reindexa protocolos, bases de conhecimento ou publicações na pesquisa (Solr).

       *Tela: Indexação. Menu: Infra › Indexação.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_assinante_unidade_alterar``
     - Altera um vínculo entre assinatura de unidade e unidade já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_grupo_contato_alterar``
     - Altera um contato em grupo de contatos já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_orgao_pesquisa_alterar``
     - Altera um órgão liberado na pesquisa de outro órgão já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_mod_cj_estilos_item_alterar``
     - Altera um item de conjunto de estilos em seção de modelo já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_secao_modelo_estilo_alterar``
     - Altera um estilo permitido em seção de modelo já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_serie_plano_trabalho_alterar``
     - Altera um tipo de documento de plano de trabalho já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_sinalizacao_fed_unidade_alterar``
     - Pelo nome: altera uma sinalização do SEI Federação por unidade já cadastrada.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_usuario_grupo_acomp_configurar``
     - Escolhe os grupos de acompanhamento especial que o usuário vê.

       *Tela: Grupos de Acompanhamentos Especiais Selecionados.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_marcador_configurar``
     - Escolhe os marcadores que o usuário vê.

       *Tela: Marcadores Selecionados.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_tipo_prioridade_configurar``
     - Escolhe os tipos de prioridade que o usuário vê.

       *Tela: Tipos de Prioridades Selecionadas.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SEI
     - ``rel_usuario_tipo_proced_configurar``
     - Escolhe os tipos de processo que o usuário vê.

       *Tela: Tipos de Processos Selecionados.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``rel_usuario_usuario_unidade_configurar``
     - Escolhe os usuários que aparecem na atribuição de processos.

       *Tela: Usuários Selecionados.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``situacao_alterar``
     - Altera um ponto de controle já cadastrado.

       *Tela: Alterar Ponto de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``email_unidade_alterar``
     - Altera um e-mail da unidade já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_alterar``
     - Altera um grupo de unidades da unidade (envio) já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_institucional_alterar``
     - Altera um grupo de unidades institucional já cadastrado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - não
     - Geral
   * - SEI
     - ``orgao_alterar``
     - Altera um órgão já cadastrado.

       *Tela: Alterar Órgão.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``orgao_historico_alterar``
     - Altera um histórico de sigla e descrição do órgão já cadastrado.

       *Tela: Alterar Histórico do Órgão.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_alterar``
     - Altera uma unidade já cadastrada.

       *Tela: Alterar Unidade.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_historico_alterar``
     - Altera um histórico de sigla e descrição da unidade já cadastrado.

       *Tela: Alterar Histórico da Unidade.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_migrar``
     - Migra os dados de uma unidade para outra.

       *Tela: Migrar Dados da Unidade. Menu: Administração › Unidades › Migrar Dados.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_alterar``
     - Altera um usuário já cadastrado.

       *Tela: Alterar Usuário.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_configurar``
     - Altera as configurações pessoais do usuário.

       *Tela: Alterar Configuração.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_sistema_alterar``
     - Altera um usuário de sistema (integração por serviço) já cadastrado.

       *Tela: Alterar Sistema.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SIP
     - ``hierarquia_alterar``
     - Altera uma hierarquia de unidades já cadastrada.

       *Tela: Alterar Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``orgao_alterar``
     - Altera um órgão já cadastrado.

       *Tela: Alterar Órgão.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``rel_hierarquia_unidade_alterar``
     - Altera uma unidade na hierarquia já cadastrada.

       *Tela: Alterar Unidade na Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``unidade_alterar``
     - Altera uma unidade já cadastrada.

       *Tela: Alterar Unidade.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_alterar``
     - Altera um usuário já cadastrado.

       *Tela: Alterar Usuário.*
     - Usuário, unidade e órgão
     - sim
     - Geral

Desativar e reativar
--------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``usuario_externo_desativar``
     - Desativa um usuário externo: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Usuários Externos.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``usuario_externo_reativar``
     - Reativa um usuário externo desativado.

       *Tela: Reativar Usuários Externos. Menu: Administração › Usuários Externos › Reativar.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``etapa_trabalho_desativar``
     - Desativa uma etapa de plano de trabalho: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``etapa_trabalho_reativar``
     - Reativa uma etapa de plano de trabalho desativada.

       *Tela: Reativar Etapas de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_desativar``
     - Desativa um item de etapa de plano de trabalho: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``item_etapa_reativar``
     - Reativa um item de etapa de plano de trabalho desativado.

       *Tela: Reativar Itens da Etapa.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``marcador_desativar``
     - Desativa um marcador: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Marcadores.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``marcador_reativar``
     - Reativa um marcador desativado.

       *Tela: Reativar Marcadores.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_desativar``
     - Desativa um plano de trabalho: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Planos de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``plano_trabalho_reativar``
     - Reativa um plano de trabalho desativado.

       *Tela: Reativar Planos de Trabalho.*
     - Acompanhamento, prazos e marcadores
     - sim
     - Geral
   * - SEI
     - ``cargo_desativar``
     - Desativa um cargo: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Cargos.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``cargo_reativar``
     - Reativa um cargo desativado.

       *Tela: Reativar Cargo. Menu: Contatos › Cargos › Reativar.*
     - Assinatura
     - sim
     - Geral
   * - SIP
     - ``infra_regra_auditoria_desativar``
     - Desativa uma regra de auditoria replicada do SIP: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``infra_regra_auditoria_reativar``
     - Reativa uma regra de auditoria replicada do SIP desativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - não
     - 
   * - SIP
     - ``regra_auditoria_desativar``
     - Desativa uma regra de auditoria: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Auditoria
     - sim
     - Geral
   * - SIP
     - ``regra_auditoria_reativar``
     - Reativa uma regra de auditoria desativada.

       *Tela: Reativar Regras de Auditoria.*
     - Auditoria
     - sim
     - Geral
   * - SEI
     - ``bloco_desativar``
     - Desativa um bloco: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``bloco_reativar``
     - Reativa um bloco desativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``grupo_bloco_desativar``
     - Desativa um grupo de blocos: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Grupos de Blocos.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``grupo_bloco_reativar``
     - Reativa um grupo de blocos desativado.

       *Tela: Reativar Grupos de Blocos.*
     - Bloco
     - sim
     - Geral
   * - SEI
     - ``contato_desativar``
     - Desativa um contato: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Contatos.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``contato_desativar_temporario``
     - Desativa contatos temporários pelo relatório de contatos temporários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_reativar``
     - Reativa um contato desativado.

       *Tela: Reativar Contato. Menu: Contatos › Reativar.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_institucional_desativar``
     - Desativa um grupo de contatos institucional: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``grupo_contato_institucional_reativar``
     - Reativa um grupo de contatos institucional desativado.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Contatos › Reativar.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``tipo_contato_desativar``
     - Desativa um tipo de contato: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Contato.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``tipo_contato_reativar``
     - Reativa um tipo de contato desativado.

       *Tela: Reativar Tipo de Contato. Menu: Contatos › Tipos › Reativar.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``titulo_desativar``
     - Desativa um título (de contato): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Títulos.*
     - Contato
     - sim
     - 
   * - SEI
     - ``titulo_reativar``
     - Reativa um título (de contato) desativado.

       *Tela: Reativar Títulos. Menu: Contatos › Títulos › Reativar.*
     - Contato
     - sim
     - 
   * - SEI
     - ``tratamento_desativar``
     - Desativa um tratamento (forma de tratamento do contato): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tratamentos.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``tratamento_reativar``
     - Reativa um tratamento (forma de tratamento do contato) desativado.

       *Tela: Reativar Tratamento. Menu: Contatos › Tratamentos › Reativar.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``vocativo_desativar``
     - Desativa um vocativo: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Vocativos.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``vocativo_reativar``
     - Reativa um vocativo desativado.

       *Tela: Reativar Vocativo. Menu: Contatos › Vocativos › Reativar.*
     - Contato
     - sim
     - Geral
   * - SEI
     - ``acesso_federacao_desativar``
     - Desativa um acesso concedido pelo SEI Federação: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``acesso_federacao_reativar``
     - Reativa um acesso concedido pelo SEI Federação desativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``hipotese_legal_desativar``
     - Desativa uma hipótese legal de restrição de acesso: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Hipóteses Legais.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``hipotese_legal_reativar``
     - Reativa uma hipótese legal de restrição de acesso desativada.

       *Tela: Reativar Hipóteses Legais. Menu: Administração › Hipóteses Legais › Reativar.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``procedimento_credencial_ativar``
     - Ativa credencial de processo sigiloso na unidade.

       *Tela: Ativação de Credencial na Unidade.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``modelo_desativar``
     - Desativa um modelo de documento (editor): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Modelos.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``modelo_reativar``
     - Reativa um modelo de documento (editor) desativado.

       *Tela: Reativar Modelos. Menu: Administração › Editor › Modelos › Reativar.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``secao_modelo_desativar``
     - Desativa uma seção de modelo de documento: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Seções.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``secao_modelo_reativar``
     - Reativa uma seção de modelo de documento desativada.

       *Tela: Reativar Seções.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_desativar``
     - Desativa um tipo de documento: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Documento.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``serie_reativar``
     - Reativa um tipo de documento desativado.

       *Tela: Reativar Tipos de Documento. Menu: Administração › Tipos de Documento › Reativar.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_conferencia_desativar``
     - Desativa um tipo de conferência de documento digitalizado: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Conferência.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_conferencia_reativar``
     - Reativa um tipo de conferência de documento digitalizado desativado.

       *Tela: Reativar Tipos de Conferência. Menu: Administração › Tipos de Conferência › Reativar.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_formulario_desativar``
     - Desativa um tipo de formulário: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Formulários.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``tipo_formulario_reativar``
     - Reativa um tipo de formulário desativado.

       *Tela: Reativar Tipos de Formulários. Menu: Administração › Tipos de Formulários › Reativar.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``acao_federacao_desativar``
     - Desativa uma ação do SEI Federação (pedido trocado entre instalações): deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``grupo_federacao_institucional_desativar``
     - Desativa um grupo de órgãos do SEI Federação institucional: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``grupo_federacao_institucional_reativar``
     - Reativa um grupo de órgãos do SEI Federação institucional desativado.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Federação › Reativar.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``instalacao_federacao_desativar``
     - Desativa uma instalação do SEI Federação: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Instalações do SEI Federação.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``instalacao_federacao_reativar``
     - Reativa uma instalação do SEI Federação desativada.

       *Tela: Instalações do SEI Federação.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``orgao_federacao_desativar``
     - Desativa um órgão de outra instalação do SEI Federação: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``orgao_federacao_reativar``
     - Reativa um órgão de outra instalação do SEI Federação desativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_desativar``
     - Desativa uma unidade de outra instalação do SEI Federação: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``unidade_federacao_reativar``
     - Reativa uma unidade de outra instalação do SEI Federação desativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_desativar``
     - Desativa um usuário de outra instalação do SEI Federação: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``usuario_federacao_reativar``
     - Reativa um usuário de outra instalação do SEI Federação desativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - 
   * - SEI
     - ``arquivo_extensao_desativar``
     - Desativa uma extensão de arquivo permitida: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Extensões de Arquivos Permitidas.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``arquivo_extensao_reativar``
     - Reativa uma extensão de arquivo permitida desativada.

       *Tela: Reativar Extensões de Arquivos. Menu: Administração › Extensões de Arquivos Permitidas › Reativar.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``lugar_localizador_desativar``
     - Desativa um lugar de localizador: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Lugares de Localizadores.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``lugar_localizador_reativar``
     - Reativa um lugar de localizador desativado.

       *Tela: Reativar Lugares de Localizadores. Menu: Localizadores › Lugares › Reativar.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``revisao_avaliacao_desativar``
     - Desativa uma revisão de avaliação documental: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - Gestão Documental
   * - SEI
     - ``tipo_localizador_desativar``
     - Desativa um tipo de localizador: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Localizadores.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``tipo_localizador_reativar``
     - Reativa um tipo de localizador desativado.

       *Tela: Reativar Tipos de Localizadores. Menu: Localizadores › Tipos › Reativar.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``tipo_suporte_desativar``
     - Desativa um tipo de suporte (meio físico): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Suporte.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``tipo_suporte_reativar``
     - Reativa um tipo de suporte (meio físico) desativado.

       *Tela: Reativar Tipos de Suporte. Menu: Localizadores › Suportes › Reativar.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``email_sistema_desativar``
     - Desativa um modelo de e-mail do sistema: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: E-mails do Sistema.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``email_sistema_reativar``
     - Reativa um modelo de e-mail do sistema desativado.

       *Tela: Reativar E-mails do Sistema.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``infra_agendamento_tarefa_desativar``
     - Desativa um agendamento de tarefa: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Agendamentos de Tarefas.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_agendamento_tarefa_reativar``
     - Reativa um agendamento de tarefa desativado.

       *Tela: Reativar Agendamentos de Tarefas.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_atributo_sessao_reativar``
     - Reativa um atributo de sessão do usuário desativado.

       *Tela: Atributos de Sessão.*
     - Infraestrutura do sistema
     - não
     - Geral
   * - SEI
     - ``infra_editor_comentario_desativar``
     - Desativa um comentário no texto do editor: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``infra_editor_comentario_reativar``
     - Pelo nome: reativa um comentário no texto do editor desativado.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``replicacao_federacao_desativar``
     - Desativa uma replicação para o SEI Federação: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Replicações para o SEI Federação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``replicacao_federacao_reativar``
     - Reativa uma replicação para o SEI Federação desativada.

       *Tela: Reativar Replicações do SEI Federação.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``servico_desativar``
     - Desativa um serviço de integração (web service): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SEI
     - ``servico_reativar``
     - Reativa um serviço de integração (web service) desativado.

       *Tela: Reativar Serviços.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``email_sistema_desativar``
     - Desativa um modelo de e-mail do sistema: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: E-mails do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``email_sistema_reativar``
     - Reativa um modelo de e-mail do sistema desativado.

       *Tela: Reativar E-mails do Sistema.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``infra_agendamento_tarefa_desativar``
     - Desativa um agendamento de tarefa: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Agendamentos de Tarefas.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``infra_agendamento_tarefa_reativar``
     - Reativa um agendamento de tarefa desativado.

       *Tela: Reativar Agendamentos de Tarefas.*
     - Infraestrutura do sistema
     - não
     - 
   * - SIP
     - ``servico_sso_desativar``
     - Desativa um serviço de login único (SSO): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Serviços de Login Único  (Single Sign-On).*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``servico_sso_reativar``
     - Reativa um serviço de login único (SSO) desativado.

       *Tela: Reativar Serviços SSO.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``codigo_acesso_desativar``
     - Desativa uma habilitação de autenticação em dois fatores: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Habilitações de Autenticação em 2 Fatores (2FA).*
     - Login, sessão e senha
     - sim
     - Geral
   * - SIP
     - ``codigo_acesso_reativar``
     - Reativa uma habilitação de autenticação em dois fatores desativada.

       *Tela: Reativar Autenticação em 2 Fatores.*
     - Login, sessão e senha
     - sim
     - Geral
   * - SIP
     - ``grupo_perfil_desativar``
     - Desativa um grupo de perfis: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Grupos de Perfis.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``grupo_perfil_reativar``
     - Reativa um grupo de perfis desativado.

       *Tela: Reativar Grupos de Perfis.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_desativar``
     - Desativa um perfil: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Perfis.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``perfil_reativar``
     - Reativa um perfil desativado.

       *Tela: Reativar Perfis. Menu: Perfis › Reativar.*
     - Permissões e perfis
     - sim
     - 
   * - SEI
     - ``assunto_desativar``
     - Desativa um assunto da tabela de classificação: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Assuntos.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``assunto_reativar``
     - Reativa um assunto da tabela de classificação desativado.

       *Tela: Reativar Assunto.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tabela_assuntos_ativar``
     - Torna uma tabela de assuntos a tabela em uso.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_prioridade_desativar``
     - Desativa um tipo de prioridade: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Prioridade.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_prioridade_reativar``
     - Reativa um tipo de prioridade desativado.

       *Tela: Reativar Tipos de Prioridade. Menu: Administração › Tipos de Prioridade › Reativar.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_procedimento_desativar``
     - Desativa um tipo de processo: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Tipos de Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``tipo_procedimento_reativar``
     - Reativa um tipo de processo desativado.

       *Tela: Reativar Tipo de Processo. Menu: Administração › Tipos de Processo › Reativar.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``veiculo_publicacao_desativar``
     - Desativa um veículo de publicação: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Veículos de Publicação.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``veiculo_publicacao_reativar``
     - Reativa um veículo de publicação desativado.

       *Tela: Reativar Veículos de Publicação. Menu: Administração › Veículos de Publicação › Reativar.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SIP
     - ``item_menu_desativar``
     - Desativa um item de menu: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``menu_desativar``
     - Desativa um menu: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``recurso_desativar``
     - Desativa um recurso (ação de sistema controlada por permissão): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Recursos.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``recurso_reativar``
     - Reativa um recurso (ação de sistema controlada por permissão) desativado.

       *Tela: Reativar Recursos. Menu: Recursos › Reativar.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_desativar``
     - Desativa um sistema: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Sistemas.*
     - Sistemas, recursos e menus
     - sim
     - Geral
   * - SIP
     - ``sistema_reativar``
     - Reativa um sistema desativado.

       *Tela: Reativar Sistemas. Menu: Sistemas › Reativar.*
     - Sistemas, recursos e menus
     - sim
     - 
   * - SEI
     - ``atributo_desativar``
     - Desativa um campo de formulário: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Campos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``atributo_reativar``
     - Reativa um campo de formulário desativado.

       *Tela: Reativar Atributos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``categoria_desativar``
     - Desativa uma categoria de contato: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Categorias.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``categoria_reativar``
     - Reativa uma categoria de contato desativada.

       *Tela: Reativar Categorias. Menu: Contatos › Categorias › Reativar.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``dominio_desativar``
     - Desativa um valor de lista de campo de formulário: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``dominio_reativar``
     - Reativa um valor de lista de campo de formulário desativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_email_institucional_desativar``
     - Desativa um grupo de e-mail institucional: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_email_institucional_reativar``
     - Reativa um grupo de e-mail institucional desativado.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › E-Mail › Reativar.*
     - Tabelas e configurações administrativas
     - sim
     - 
   * - SEI
     - ``grupo_serie_desativar``
     - Desativa um grupo de tipos de documento: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Grupos de Tipos de Documento.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_serie_reativar``
     - Reativa um grupo de tipos de documento desativado.

       *Tela: Reativar Grupos de Tipos de Documento. Menu: Administração › Tipos de Documento › Grupos › Reativar.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``imagem_formato_desativar``
     - Desativa um formato de imagem permitido: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Formatos de Imagem Permitidos.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``imagem_formato_reativar``
     - Reativa um formato de imagem permitido desativado.

       *Tela: Reativar Formatos de Imagem Permitidos. Menu: Administração › Editor › Formatos de Imagem Permitidos › Reativar.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``situacao_desativar``
     - Desativa um ponto de controle: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Pontos de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``situacao_reativar``
     - Reativa um ponto de controle desativado.

       *Tela: Reativar Pontos de Controle.*
     - Tabelas e configurações administrativas
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_institucional_desativar``
     - Desativa um grupo de unidades institucional: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``grupo_unidade_institucional_reativar``
     - Reativa um grupo de unidades institucional desativado.

       *Sem tela própria: conferido dentro de outras operações. Menu: Administração › Grupos Institucionais › Envio › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_desativar``
     - Desativa uma unidade: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Unidades.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``unidade_reativar``
     - Reativa uma unidade desativada.

       *Tela: Reativar Unidades. Menu: Administração › Unidades › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_desativar``
     - Desativa um usuário: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Usuários.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_reativar``
     - Reativa um usuário desativado.

       *Tela: Reativar Usuários. Menu: Administração › Usuários › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SEI
     - ``usuario_sistema_desativar``
     - Desativa um usuário de sistema (integração por serviço): deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Sistemas.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SEI
     - ``usuario_sistema_reativar``
     - Reativa um usuário de sistema (integração por serviço) desativado.

       *Tela: Reativar Sistemas. Menu: Administração › Sistemas › Reativar.*
     - Usuário, unidade e órgão
     - não
     - 
   * - SIP
     - ``hierarquia_desativar``
     - Desativa uma hierarquia de unidades: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Hierarquias.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``hierarquia_reativar``
     - Reativa uma hierarquia de unidades desativada.

       *Tela: Reativar Hierarquia. Menu: Hierarquias › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``orgao_desativar``
     - Desativa um órgão: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``orgao_reativar``
     - Reativa um órgão desativado.

       *Sem tela própria: conferido dentro de outras operações. Menu: Órgãos › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``rel_hierarquia_unidade_desativar``
     - Desativa uma unidade na hierarquia: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Montar Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``rel_hierarquia_unidade_reativar``
     - Reativa uma unidade na hierarquia desativada.

       *Tela: Montar Hierarquia.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``unidade_desativar``
     - Desativa uma unidade: deixa de ser oferecida para novo uso, mas continua no banco e pode ser reativada.

       *Tela: Unidades.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``unidade_reativar``
     - Reativa uma unidade desativada.

       *Tela: Reativar Unidades. Menu: Unidades › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_desativar``
     - Desativa um usuário: deixa de ser oferecido para novo uso, mas continua no banco e pode ser reativado.

       *Tela: Usuários.*
     - Usuário, unidade e órgão
     - sim
     - Geral
   * - SIP
     - ``usuario_reativar``
     - Reativa um usuário desativado.

       *Tela: Reativar Usuários. Menu: Usuários › Reativar.*
     - Usuário, unidade e órgão
     - sim
     - Geral

Tramitar e controlar processo
-----------------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``acesso_externo_cancelar``
     - Cancela a disponibilização de acesso externo a um processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - 
   * - SEI
     - ``acesso_externo_disponibilizar``
     - Disponibiliza acesso externo a um processo para usuário externo ou interessado.

       *Tela: Disponibilização de Acesso Externo.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``assinatura_externa_cancelar``
     - Cancela a liberação de assinatura de documento por usuário externo.

       *Tela: Cancelamento de Disponibilização de Acesso Externo.*
     - Acesso externo e usuário externo
     - sim
     - 
   * - SEI
     - ``termo_uso_cancelar_liberacao``
     - Cancela a liberação de um termo de uso.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``usuario_externo_enviar_cadastro``
     - Envia o cadastro de usuário externo para liberação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``usuario_externo_termo_bloquear``
     - Bloqueia o usuário externo que recusou o termo de uso.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``atividade_enviar``
     - Registra o envio do processo para outra unidade (andamento de tramitação).

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``controle_prazo_concluir``
     - Conclui um controle de prazo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acompanhamento, prazos e marcadores
     - sim
     - 
   * - SEI
     - ``base_conhecimento_cancelar_liberacao``
     - Cancela a liberação de um procedimento da base de conhecimento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - sim
     - Geral
   * - SEI
     - ``bloco_atribuir``
     - Atribui um bloco a um usuário da unidade.

       *Tela: Atribuir Bloco.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_cancelar_disponibilizacao``
     - Cancela a disponibilização de um bloco para outras unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_concluir``
     - Conclui um bloco.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_disponibilizar``
     - Disponibiliza um bloco para outras unidades.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_reabrir``
     - Reabre um bloco concluído.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``bloco_retornar``
     - Devolve um bloco disponibilizado à unidade de origem.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - sim
     - 
   * - SEI
     - ``acesso_federacao_cancelar``
     - Cancela o envio de um processo para outro órgão pelo SEI Federação.

       *Tela: Cancelamento de Envio para o SEI Federação.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``acesso_federacao_enviar``
     - Envia o processo para outro órgão pelo SEI Federação.

       *Tela: Envio para o SEI Federação.*
     - Credencial e sigilo
     - sim
     - Geral
   * - SEI
     - ``procedimento_credencial_cancelar``
     - Cancela a credencial de processo sigiloso pelo acervo da unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Credencial e sigilo
     - não
     - Geral
   * - SEI
     - ``documento_cancelar``
     - Cancelar documento.

       *Tela: Cancelar Documento.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``documento_ciencia``
     - Registra ciência no documento.

       *Tela: Ciência no Documento.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_email_circular``
     - Envia por e-mail um documento circular.

       *Tela: Enviar Circular.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_enviar_email``
     - Envia documento por correspondência eletrônica (e-mail).

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``documento_mover``
     - Move um documento para outro processo.

       *Tela: Mover Documento.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_receber``
     - Incluir documento externo.

       *Tela: Registrar Documento Externo.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``novidade_cancelar_liberacao``
     - Cancela a liberação de uma novidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``email_encaminhar``
     - Encaminha um e-mail registrado no processo.

       *Tela: Enviar Correspondência Eletrônica.*
     - E-mail e notificação
     - não
     - 
   * - SEI
     - ``email_enviar``
     - Envia e-mail pelo processo (o e-mail vira documento do processo).

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - sim
     - 
   * - SEI
     - ``email_enviar_circular``
     - Envia e-mail de documento circular aos destinatários.

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - sim
     - 
   * - SEI
     - ``email_upload_anexo``
     - Envia anexo para e-mail ou circular.

       *Sem tela própria: conferido dentro de outras operações.*
     - E-mail e notificação
     - não
     - 
   * - SEI
     - ``instalacao_federacao_bloquear``
     - Bloqueia uma instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - Geral
   * - SEI
     - ``arquivamento_arquivar``
     - Arquiva documentos físicos em um localizador.

       *Tela: Arquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_cancelar``
     - Cancela o arquivamento de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``arquivamento_cancelar_recebimento``
     - Cancela o recebimento de documento físico para arquivamento.

       *Tela: Arquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_cancelar_solicitacao_desarquivamento``
     - Cancela uma solicitação de desarquivamento.

       *Tela: Desarquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_desarquivar``
     - Desarquiva documentos físicos de um localizador.

       *Tela: Desarquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_eliminar``
     - Registra a eliminação de documentos arquivados.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_receber``
     - Recebe documento físico para arquivamento na unidade de arquivo.

       *Tela: Arquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``arquivamento_solicitar_desarquivamento``
     - Solicita o desarquivamento de documento físico.

       *Tela: Solicitar Desarquivamento.*
     - Gestão documental e arquivamento
     - sim
     - 
   * - SEI
     - ``edital_eliminacao_eliminar``
     - Elimina os processos de um edital de eliminação.

       *Tela: Eliminar Processos do Edital.*
     - Gestão documental e arquivamento
     - não
     - Gestão Documental
   * - SEI
     - ``replicacao_federacao_agendar``
     - Agenda a replicação de dados para o SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SIP
     - ``ajuda_variaveis_email_sistema``
     - Mostra as variáveis que podem ser usadas nos modelos de e-mail do SIP.

       *Tela: Variáveis Disponíveis.*
     - Infraestrutura do sistema
     - não
     - 
   * - SEI
     - ``procedimento_finalizar_ouvidoria``
     - Registra o atendimento e finaliza processo de ouvidoria.

       *Tela: Registro de Atendimento.*
     - Ouvidoria
     - sim
     - Geral
   * - SEI
     - ``procedimento_reencaminhar_ouvidoria``
     - Corrige o encaminhamento de processo de ouvidoria.

       *Tela: Correção de Encaminhamento.*
     - Ouvidoria
     - sim
     - Geral
   * - SEI
     - ``solicitacao_ouvidoria_bloquear``
     - Restringe o acesso a uma solicitação de ouvidoria.

       *Tela: Restringir acesso para a ouvidoria.*
     - Ouvidoria
     - não
     - Geral
   * - SEI
     - ``solicitacao_ouvidoria_desbloquear``
     - Remove a restrição de acesso de uma solicitação de ouvidoria.

       *Tela: Remover restrição de acesso da ouvidora.*
     - Ouvidoria
     - não
     - Geral
   * - SEI
     - ``procedimento_anexado_ciencia``
     - Registra ciência em processo anexado.

       *Tela: Ciência no Processo Anexado.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_anexar``
     - Anexa um processo a outro.

       *Tela: Anexação de Processos.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_autuar``
     - Pelo nome: autua o processo (registro de autuação).

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_bloquear``
     - Bloqueia o processo contra alterações (vale para processo não anexado e não sigiloso).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_ciencia``
     - Registra ciência no processo.

       *Tela: Ciência no Processo.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_concluir``
     - Concluir processo na unidade.

       *Tela: Conclusão de Processo.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_desanexar``
     - Desanexa um processo anexado.

       *Tela: Desanexar Processo.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_desbloquear``
     - Desbloqueia o processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_enviar``
     - Enviar processo para outra unidade.

       *Tela: Enviar Processo.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_enviar_email``
     - Envia correspondência eletrônica (e-mail) pelo processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_reabrir``
     - Reabrir processo na unidade.

       *Tela: Reabrir Processo.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_receber``
     - Recebe o processo na unidade (marca como recebido).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_relacionar``
     - Relaciona o processo a outros processos.

       *Tela: Relacionamentos do Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_remover_sobrestamento``
     - Remove o sobrestamento de um processo.

       *Tela: Remover Sobrestamento.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_sobrestar``
     - Sobrestá um processo (suspende o andamento).

       *Tela: Sobrestamento.*
     - Processo
     - sim
     - 
   * - SEI
     - ``protocolo_cancelar``
     - Cancela um protocolo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``publicacao_agendar``
     - Agenda a publicação de um documento.

       *Tela: Agendar Publicação.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``publicacao_cancelar_agendamento``
     - Cancela o agendamento de publicação de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Publicação e imprensa
     - sim
     - Geral
   * - SEI
     - ``ajuda_variaveis_email_sistema``
     - Mostra as variáveis que podem ser usadas nos modelos de e-mail do sistema.

       *Tela: Variáveis Disponíveis.*
     - Tabelas e configurações administrativas
     - não
     - 
   * - SIP
     - ``usuario_bloquear``
     - Bloqueia um usuário: ele não consegue entrar nos sistemas.

       *Tela: Bloquear Usuário.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``usuario_desbloquear``
     - Desbloqueia um usuário.

       *Tela: Desbloquear Usuário.*
     - Usuário, unidade e órgão
     - sim
     - 

Visualizar, baixar e imprimir
-----------------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``assinatura_download_p7s``
     - Baixa o arquivo p7s de uma assinatura com certificado digital.

       *Sem tela própria: conferido dentro de outras operações.*
     - Assinatura
     - não
     - Geral
   * - SEI
     - ``base_conhecimento_download_anexo``
     - Baixa anexo de um procedimento da base de conhecimento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - sim
     - 
   * - SEI
     - ``base_conhecimento_visualizar``
     - Abre um procedimento da base de conhecimento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - sim
     - 
   * - SEI
     - ``contato_imprimir_etiquetas``
     - Imprime etiquetas de endereçamento de contatos.

       *Tela: Etiquetas de Contatos.*
     - Contato
     - não
     - 
   * - SEI
     - ``contato_pdf_etiquetas``
     - Gera PDF de etiquetas de endereçamento dos contatos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Contato
     - não
     - 
   * - SEI
     - ``anexo_download``
     - Baixar anexo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - 
   * - SEI
     - ``documento_download_anexo``
     - Baixar o arquivo de um documento externo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Visualização de Documentos
   * - SEI
     - ``documento_imprimir_web``
     - Imprimir documento pelo botão Imprimir do SEI.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``documento_imprimir_word``
     - Imprimir documento em formato Word.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Documento
     - não
     - Geral
   * - SEI
     - ``documento_visualizar``
     - Abrir o conteúdo de um documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Visualização de Documentos
   * - SEI
     - ``editor_visualizar_codigo_fonte``
     - Mostra o código HTML do texto no editor.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``tipo_formulario_visualizar``
     - Mostra a prévia de um tipo de formulário.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - não
     - 
   * - SEI
     - ``lixeira_download``
     - Baixa o arquivo de um documento que está na lixeira.

       *Tela: Lixeira.*
     - Gestão documental e arquivamento
     - sim
     - Geral
   * - SEI
     - ``localizador_imprimir_etiqueta``
     - Imprime etiquetas de localizadores.

       *Tela: Etiquetas de Localizadores.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``localizador_imprimir_etiqueta_pdf``
     - Gera PDF da etiqueta de um localizador.

       *Sem tela própria: conferido dentro de outras operações.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``localizador_protocolos_imprimir``
     - Pelo nome: imprime a lista de documentos de um localizador.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``localizador_protocolos_imprimir_pdf``
     - Pelo nome: gera PDF da lista de documentos de um localizador.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Gestão documental e arquivamento
     - não
     - 
   * - SEI
     - ``exibir_arquivo``
     - Entrega ao navegador um arquivo gerado (PDF, ZIP, planilha).

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - 
   * - SEI
     - ``estatisticas_grafico_exibir``
     - Exibe um gráfico de estatística.

       *Sem tela própria: conferido dentro de outras operações.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``painel_controle_visualizar``
     - Mostra o painel de controle.

       *Tela: Painel de Controle. Menu: Painel de Controle.*
     - Pesquisa, estatística e relatório
     - não
     - 
   * - SEI
     - ``arvore_processar_html``
     - Monta o HTML da árvore do processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``arvore_visualizar``
     - Mostra a árvore do processo.

       *Tela: Visualizar Árvore.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_controlar_visualizacao``
     - Alterna a tela Controle de Processos entre a visualização resumida e a detalhada.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_download_anexo``
     - Baixar anexo pelo processo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - sim
     - 
   * - SEI
     - ``procedimento_gerar_pdf``
     - Gerar PDF do processo (todos ou parte dos documentos).

       *Tela: Geração de PDF de Processo do SEI Federação.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_gerar_zip``
     - Gerar ZIP do processo.

       *Tela: Gerar Arquivo ZIP do Processo.*
     - Processo
     - sim
     - Geral
   * - SEI
     - ``procedimento_imprimir_etiqueta``
     - Pelo nome: imprime a etiqueta do processo.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_imprimir_etiqueta_pdf``
     - Pelo nome: gera PDF da etiqueta do processo.

       *Sem uso no código do core: ter ou não esta permissão não muda nada.*
     - Processo
     - não
     - 
   * - SEI
     - ``procedimento_visualizar``
     - Abrir o processo (árvore de documentos).

       *Tela: Árvore Montar.*
     - Processo
     - sim
     - Visualização de Processos
   * - SEI
     - ``protocolo_visualizar``
     - Abre um protocolo (processo ou documento).

       *Sem tela própria: conferido dentro de outras operações.*
     - Processo
     - não
     - 

Conceder, cassar e renunciar acesso
-----------------------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``assinatura_externa_liberar``
     - Libera um documento para ser assinado por usuário externo.

       *Tela: Liberação de Assinatura Externa.*
     - Acesso externo e usuário externo
     - não
     - 
   * - SEI
     - ``termo_uso_liberar``
     - Libera um termo de uso para aceite dos usuários externos.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Geral
   * - SEI
     - ``base_conhecimento_liberar``
     - Libera um procedimento da base de conhecimento para consulta.

       *Sem tela própria: conferido dentro de outras operações.*
     - Base de conhecimento
     - sim
     - Geral
   * - SEI
     - ``credencial_assinatura_cassar``
     - Cassa a credencial de assinatura em processo sigiloso.

       *Tela: Cassação de Credencial de Assinatura.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``credencial_assinatura_conceder``
     - Concede credencial para assinar documento em processo sigiloso.

       *Tela: Concessão de Credencial de Assinatura.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``procedimento_credencial_cassar``
     - Cassa a credencial de acesso a processo sigiloso.

       *Tela: Cassação de Credencial.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``procedimento_credencial_conceder``
     - Conceder credencial de acesso a processo sigiloso.

       *Tela: Concessão de Credencial.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``procedimento_credencial_renovar``
     - Renova a credencial de acesso a processo sigiloso.

       *Tela: Renovação de Credencial.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``procedimento_credencial_renunciar``
     - Renuncia à própria credencial de acesso a processo sigiloso.

       *Tela: Renunciar Credencial.*
     - Credencial e sigilo
     - não
     - 
   * - SEI
     - ``procedimento_credencial_transferir``
     - Transfere a credencial de processo sigiloso para outro usuário.

       *Tela: Transferência de Credencial.*
     - Credencial e sigilo
     - sim
     - 
   * - SEI
     - ``novidade_liberar``
     - Libera uma novidade para ser exibida aos usuários.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``instalacao_federacao_liberar``
     - Libera uma instalação do SEI Federação.

       *Sem tela própria: conferido dentro de outras operações.*
     - Federação
     - sim
     - Geral
   * - SIP
     - ``permissao_atribuir_em_bloco``
     - Atribui o mesmo perfil a vários usuários ou unidades de uma vez.

       *Tela: Atribuir Permissões em Bloco. Menu: Permissões › Atribuição em Bloco.*
     - Permissões e perfis
     - não
     - Geral
   * - SIP
     - ``permissao_delegar``
     - Delega uma permissão do próprio usuário a outro.

       *Tela: Delegar Permissões.*
     - Permissões e perfis
     - sim
     - Geral
   * - SIP
     - ``permissao_listar_administradas``
     - Lista as permissões que o usuário administra (Permissões > Administradas).

       *Sem tela própria: conferido dentro de outras operações. Menu: Permissões › Administradas.*
     - Permissões e perfis
     - sim
     - 
   * - SIP
     - ``permissao_listar_pessoais``
     - Lista as permissões do próprio usuário (Permissões > Pessoais).

       *Sem tela própria: conferido dentro de outras operações. Menu: Permissões › Pessoais.*
     - Permissões e perfis
     - sim
     - 

Login, sessão e senha
---------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``usuario_externo_aceite``
     - Registra o aceite do termo de uso pelo usuário externo.

       *Tela: Acesso Externo - Aceite.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``usuario_externo_alterar_senha``
     - Usuário externo altera a própria senha.

       *Tela: Alteração de Senha.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``usuario_externo_gerar_senha``
     - Gera nova senha para usuário externo e envia por e-mail.

       *Tela: Geração de Senha para Usuário Externo.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``usuario_externo_logar``
     - Login do usuário externo.

       *Tela: Acesso Externo - Logar.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SEI
     - ``usuario_externo_sair``
     - Encerra a sessão do usuário externo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Acesso externo e usuário externo
     - sim
     - Acessos e Usuários Externos
   * - SIP
     - ``assinatura_sso``
     - Assina documento com o login único (SSO).

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - sim
     - Geral
   * - SIP
     - ``login_padrao``
     - Login pela tela padrão do SIP (usuário e senha).

       *Sem tela própria: conferido dentro de outras operações.*
     - Login, sessão e senha
     - sim
     - Geral
   * - SIP
     - ``login_sso``
     - Login pelo login único (SSO), como gov.br.

       *Sem tela própria: conferido dentro de outras operações.*
     - Login, sessão e senha
     - sim
     - Geral
   * - SIP
     - ``login_unificado``
     - Entra em outro sistema do SIP por link assinado, sem pedir a senha de novo.

       *Sem tela própria: conferido dentro de outras operações.*
     - Login, sessão e senha
     - sim
     - Geral
   * - SIP
     - ``usuario_pausar_2fa``
     - Pausa a autenticação em dois fatores de um usuário por um período.

       *Tela: Pausar Autenticação em 2 Fatores.*
     - Usuário, unidade e órgão
     - sim
     - 
   * - SIP
     - ``usuario_remover_pausa_2fa``
     - Remove a pausa da autenticação em dois fatores.

       *Tela: Remover Pausa da Autenticação em 2 Fatores.*
     - Usuário, unidade e órgão
     - sim
     - 

Assinar e autenticar
--------------------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SEI
     - ``documento_assinar``
     - Assinar documento.

       *Tela: Assinatura de Documento.*
     - Assinatura
     - sim
     - Geral
   * - SEI
     - ``bloco_assinatura_listar_disponibilizados``
     - Lista os blocos de assinatura disponibilizados para a unidade.

       *Sem tela própria: conferido dentro de outras operações.*
     - Bloco
     - não
     - 
   * - SEI
     - ``documento_visualizar_conteudo_assinatura``
     - Ver o conteúdo assinado do documento.

       *Sem tela própria: conferido dentro de outras operações.*
     - Documento
     - sim
     - Geral
   * - SEI
     - ``ajuda_variaveis_tarjas``
     - Mostra as variáveis que podem ser usadas nas tarjas de assinatura.

       *Tela: Variáveis Disponíveis na Tarja.*
     - Tabelas e configurações administrativas
     - não
     - 

Outras
------

.. list-table::
   :header-rows: 1
   :class: recursos-tabela

   * - Sistema
     - Recurso
     - Descrição
     - Área
     - Grava
     - Regra nativa
   * - SIP
     - ``infra_navegador_alertar``
     - Mostra alerta de navegador não homologado.

       *Sem tela própria: conferido dentro de outras operações.*
     - Infraestrutura do sistema
     - não
     - 


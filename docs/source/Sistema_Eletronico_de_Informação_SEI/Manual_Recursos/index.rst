===================================
Manual dos Recursos do SEI e do SIP
===================================

.. image:: ilustracao-claro.svg
   :class: only-light
   :width: 100%
   :alt: Lista de registros de auditoria do SEI, com uma lupa sobre a linha procurada

.. image:: ilustracao-escuro.svg
   :class: only-dark
   :width: 100%
   :alt: Lista de registros de auditoria do SEI, com uma lupa sobre a linha procurada

Quem abriu este processo? Quem gerou o PDF? Quem concedeu a credencial? O SEI guarda essas respostas em lugares diferentes, e nem tudo fica registrado. Este manual mostra onde procurar cada uma, pela tela ou pelo banco, e o que precisa estar ligado para que a resposta exista.

Por onde começar?
----------------

**Quero entender o que fica registrado.** Leia :doc:`funcionamento`: as fontes de registro do SEI, como ligar uma regra de auditoria e o que o sistema não grava.

**Tenho uma pergunta de auditoria.** Comece pelos :doc:`cenarios`: 17 perguntas comuns, cada uma com o caminho na tela, os campos a preencher e a consulta SQL pronta para copiar.

**Procuro um recurso específico.** Use o :doc:`indice`: os 1.578 recursos do core descritos, com filtros por operação, área e sistema, e a indicação de quais gravam auditoria.

Antes de mais nada
-----------------

A auditoria só registra o que acontece depois de ligada: uma regra ativada hoje não recupera o que aconteceu ontem. Vale conferir agora quais regras estão ativas na instalação (ver :ref:`ativar-regra`).

:sub:`SEI 5.0.6 e SIP. V1 publicada em 08/12/2026. As consultas foram conferidas em banco localhost.`

.. toctree::
   :hidden:
   :titlesonly:

   funcionamento
   cenarios
   indice

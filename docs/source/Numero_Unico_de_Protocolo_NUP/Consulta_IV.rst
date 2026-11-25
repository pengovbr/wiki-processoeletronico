Consulta de Código de Instituição Vinculada
=================

Selecione a UF e o Município para encontrar o Código correspondente.

.. raw:: html

   <style>
     .form-group { margin-bottom: 15px; }
     select, input[type="text"] { width: 100%; padding: 8px; margin-top: 5px; max-width: 400px; box-sizing: border-box; }
     input[readonly] { background-color: #e9ecef; color: #495057; border: 1px solid #ced4da; cursor: not-allowed; }
     #nipe-resultado { margin-top: 20px; max-width: 400px; }
     #nipe-resultado .nipe-mascara { font-family: monospace; font-size: 1.15em; margin: 5px 0 15px 0; word-break: break-all; }
     #nipe-resultado .nipe-aviso { font-size: 0.9em; }
   </style>

   <div class="form-group">
     <label for="uf">UF:</label><br>
     <select id="uf" disabled><option value="">Carregando...</option></select>
   </div>

   <div class="form-group">
     <label for="municipio">Município:</label><br>
     <select id="municipio" disabled><option value="">Selecione a UF primeiro</option></select>
   </div>

   <div class="form-group">
     <label for="codigo">Código:</label><br>
     <input type="text" id="codigo" readonly placeholder="Aguardando seleção do município...">
   </div>

   <div id="nipe-resultado" style="display:none;">
     <label>Representação do NIPE:</label>
     <div class="nipe-mascara" id="nipe-mascara"></div>
     <p class="nipe-aviso">
       O código informado é meramente demonstrativo e não significa que o Município está automaticamente apto a utilizá-lo.
       Para isso, é necessário celebrar Acordo de Cooperação Técnica com o <a href="https://www.gov.br/pen/propen" target="_blank" rel="noopener">ProPEN</a>.
     </p>
   </div>

   <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>
   
   <script type="text/javascript">
     const csvUrl = 'https://raw.githubusercontent.com/pengovbr/wiki-processoeletronico/refs/heads/homologacao/docs/source/Numero_Unico_de_Protocolo_NUP/Codigos_UP_das_UF.csv'; // Lembre-se de colocar sua URL
     let dadosGlobais = [];

     const selectUf = document.getElementById('uf');
     const selectMunicipio = document.getElementById('municipio');
     const inputCodigo = document.getElementById('codigo');
     const divResultado = document.getElementById('nipe-resultado');
     const divMascara = document.getElementById('nipe-mascara');

     // Código IBGE de cada UF (https://www.ibge.gov.br/explica/codigos-dos-municipios.php)
     const codigosIbgeUF = {
       RO: '11', AC: '12', AM: '13', RR: '14', PA: '15', AP: '16', TO: '17',
       MA: '21', PI: '22', CE: '23', RN: '24', PB: '25', PE: '26', AL: '27', SE: '28', BA: '29',
       MG: '31', ES: '32', RJ: '33', SP: '35',
       PR: '41', SC: '42', RS: '43',
       MS: '50', MT: '51', GO: '52', DF: '53'
     };

     // 1. Baixar e ler o CSV
     Papa.parse(csvUrl, {
       download: true,
       header: true,
       skipEmptyLines: true,
       complete: function(results) {
         dadosGlobais = results.data;
         iniciarFiltros();
       }
     });

     // 2. Preencher a UF
     function iniciarFiltros() {
       const ufsUnicas = [...new Set(dadosGlobais.map(item => item.UF))].sort();
       popularSelect(selectUf, ufsUnicas, 'Selecione a UF');
       selectUf.disabled = false;
     }

     // 3. Mudar UF -> Preencher Municípios e limpar Código
     selectUf.addEventListener('change', function() {
       const ufSelecionada = this.value;
       
       // Limpa o campo do código sempre que a UF mudar
       inputCodigo.value = '';
       limparNipe();

       if (!ufSelecionada) {
         selectMunicipio.innerHTML = '<option value="">Selecione a UF primeiro</option>';
         selectMunicipio.disabled = true;
         return;
       }

       const municipiosFiltrados = dadosGlobais.filter(item => item.UF === ufSelecionada);
       const municipiosUnicos = [...new Set(municipiosFiltrados.map(item => item.Municipio))].sort();
       
       popularSelect(selectMunicipio, municipiosUnicos, 'Selecione o Município');
       selectMunicipio.disabled = false;
     });

     // 4. Mudar Município -> Preencher Código automaticamente
     selectMunicipio.addEventListener('change', function() {
       const ufSelecionada = selectUf.value;
       const municipioSelecionado = this.value;
       
       if (!municipioSelecionado) {
         inputCodigo.value = '';
         limparNipe();
         return;
       }

       // Busca a linha exata correspondente à UF e Município
       const linhaEncontrada = dadosGlobais.find(item => 
         item.UF === ufSelecionada && item.Municipio === municipioSelecionado
       );
       
       // Preenche a caixinha do código e a representação do NIPE
       if (linhaEncontrada) {
         inputCodigo.value = linhaEncontrada.Codigo || 'Código não cadastrado';
         exibirNipe(ufSelecionada, linhaEncontrada.Codigo);
       } else {
         inputCodigo.value = 'Código não encontrado';
         limparNipe();
       }
     });

     // Monta a máscara do NIPE: <UF IBGE>.<código IV>XXX.XXXXXX/XXXX-XX
     function exibirNipe(uf, codigoIv) {
       const codigoUf = codigosIbgeUF[uf];
       const iv = (codigoIv || '').trim();
       if (!codigoUf || !/^\d{3}$/.test(iv)) {
         limparNipe();
         return;
       }
       divMascara.innerHTML = '<strong>' + codigoUf + '</strong>.<strong>' + iv + '</strong>XXX.XXXXXX/XXXX-XX';
       divResultado.style.display = 'block';
     }

     function limparNipe() {
       divMascara.innerHTML = '';
       divResultado.style.display = 'none';
     }

     // Função auxiliar (mantida para evitar repetição de código)
     function popularSelect(elemento, arrayDeValores, textoPadrao) {
       elemento.innerHTML = `<option value="">${textoPadrao}</option>`;
       arrayDeValores.forEach(valor => {
         if(valor && valor.trim() !== "") {
           elemento.innerHTML += `<option value="${valor}">${valor}</option>`;
         }
       });
     }
   </script>

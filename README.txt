ALESSANDRA CORRETORA DE IMÓVEIS — SITE (VERSÃO DE APRESENTAÇÃO)
================================================================

COMO ABRIR
1) Descompacte o ZIP em uma pasta.
2) Dê dois cliques em index.html (abre no navegador) e navegue pelo menu.
   Para a melhor experiência (e para a música da página SOBRE), prefira abrir por um servidor local:
     - Abra um terminal dentro da pasta e rode:  python3 -m http.server 8000
     - Acesse:  http://localhost:8000
3) Use o Google Chrome, Edge, Safari ou Firefox atualizados.

PRECISA DE INTERNET (carregam de CDN)
- Fontes: Google Fonts (Cormorant Garamond e Jost). Sem internet, aparecem fontes de reserva do sistema.
- Efeito 3D da HOME: bibliotecas Three.js e GSAP (cdnjs). Sem internet, a HOME mostra a foto estática
  com o texto e a busca, sem o efeito de profundidade/aproximação.
  Para apresentar, abra o site com a internet ligada.

PÁGINAS (todas ligadas pelo mesmo menu; abrem diretamente, sem passar pela HOME)
- index.html       HOME 3D (foto com profundidade, aproximação das janelas e retorno)
- comprar.html     COMPRAR (carrossel infinito, filtros, grade, detalhe do imóvel)
- alugar.html      ALUGAR
- comerciais.html  IMÓVEIS COMERCIAIS
- sobre.html       SOBRE (storytelling + botão de música no canto inferior direito)

PASTA assets/
- assets/audio/    Trilha "Fashion House Luxury (Starry Sky)" — ONALDIN_Music (Pixabay), usada na página SOBRE.
- assets/mestres/  Imagem da HOME em 6K (AVIF e JPG), arquivos mestres. Não são carregados pelo site.
- assets/logo/     Logo oficial com letras brancas (PNG com fundo transparente).
As demais imagens (fotos, logo do cabeçalho) estão embutidas dentro dos arquivos HTML, por isso cada página
funciona sem depender de caminhos locais.

REVISÃO MOBILE / NAVEGAÇÃO (ÚLTIMA VERSÃO)
- Menu mobile: botão hambúrguer de três linhas com a indicação "MENU — TOQUE PARA EXPLORAR". Aparece em telas de até 1100 px
  (celulares e tablets); acima disso o menu horizontal do desktop continua igual. O menu abre em tela cheia com animação,
  fundo escuro, letras claras, áreas de toque de 58 px ou mais, página atual destacada em dourado, botão "FECHAR" no lugar
  do hambúrguer, fecha ao escolher uma opção e também com a tecla Esc.
- Cabeçalho: fundo escuro quase sólido (95%) com desfoque em TODAS as páginas, para as letras brancas e o botão ficarem
  legíveis em qualquer ponto da rolagem. O fundo está em uma camada própria, o que também corrige o menu aberto.
- HOME: o enquadramento mostra mais da fotografia (97% da largura da imagem, antes 90%), sem aumentar o zoom. No celular a
  tela é vertical e uma foto horizontal só consegue mostrar uma faixa dela: esse é o limite físico do formato.
  No celular, o título ganhou um halo claro bem leve para continuar legível sobre a foto.
- IMÓVEIS COMERCIAIS: textos dos filtros encurtados para não ficarem cortados no celular.

PENDÊNCIAS — LEIA ANTES DE APRESENTAR
1) PÁGINA CONTATO: NÃO EXISTE no projeto (nunca foi desenvolvida; o endereço publicado retorna 404 por isso). O item "Contato" do menu e os botões de contato
   apontam para contato.html, que NÃO EXISTE neste ZIP (o link ficará quebrado).
2) PÁGINA LANÇAMENTOS: também NÃO EXISTE no projeto (404 pelo mesmo motivo). O item "Lançamentos" do menu aponta para lancamentos.html,
   que NÃO EXISTE neste ZIP.
   Quando essas páginas existirem, basta salvá-las com esses nomes na mesma pasta do index.html.
3) IMÓVEIS DE EXEMPLO: COMPRAR, ALUGAR e IMÓVEIS COMERCIAIS mostram apenas imóveis de demonstração,
   marcados "EXEMPLO DE APRESENTAÇÃO" (preços, locais e características fictícios). As fotos dos imóveis
   comerciais são ilustrações geradas em código, e as dos outros exemplos são recortes das fotos de salas
   fornecidas pela cliente. O banner de IMÓVEIS COMERCIAIS é uma ilustração provisória.
4) INTEGRAÇÃO IMOBIBRASIL: não foi feita (depende de credenciais e documentação da API). Está PREPARADA:
   em comprar.html, alugar.html e comerciais.html, abra o arquivo em um editor de texto e procure por
   "var APP=" no início do script. Ali ficam a configuração central (provider, baseUrl, auth, endpoints,
   função mapear) e o modelo de dados. Para ativar: preencher esse bloco e trocar provider:'demo'
   por provider:'imobibrasil'.
5) WHATSAPP: o número não foi informado. Em APP.contato.whatsapp (mesmos três arquivos) coloque só dígitos,
   com DDI/DDD (ex.: 55DDDNUMERO). Enquanto vazio, os botões de contato levam para contato.html.
6) Links dos imóveis: nas páginas de listagem o detalhe abre na própria página (ex.: comprar.html#imovel-ex-001).
   No site real, cada imóvel deve ter a própria rota (definida na integração).
7) Busca da HOME: envia o visitante para comprar.html ou alugar.html (conforme Comprar/Alugar), com o tipo e a
   localização digitados. Com os dados de exemplo, a localização só encontra os nomes de exemplo
   (ex.: "Exemplo"); com dados reais passará a funcionar com cidades e bairros verdadeiros.

TESTES FEITOS (navegador Chromium, desktop 1440 px e celular 390 px)
- As 5 páginas abrem diretamente, sem erros de código e sem rolagem lateral.
- Menus, busca da HOME, carrossel automático, filtros, paginação, detalhe do imóvel, botão voltar,
  botão de música (liga, desliga) e menu do celular funcionam.
- NÃO foi possível testar neste ambiente: o efeito 3D real da HOME (sem GPU e sem acesso às bibliotecas de CDN)
  e o som audível da música. Teste esses dois pontos em um computador e em um celular reais antes da apresentação.

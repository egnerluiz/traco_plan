# Traço — Guia para retomar a primeira versão

Em 17/12/2026, o usuário considerou a primeira versão funcional concluída. A conversa chamou algumas etapas de versões 2, 3 e 4. A referência final desta etapa é o commit abaixo. Nenhuma tag de versão foi criada nesta entrega.

- Site https://egnerluiz.github.io/traco_plan/
- Repositório público https://github.com/egnerluiz/traco_plan
- Referência https://github.com/egnerluiz/traco_plan/commit/273ef2ea02c3e7bb49cab22c80b1cf47f46a9685
- O GitHub Pages publica a raiz da branch main. Um commit nessa branch atualiza o site.
- O arquivo `index.html` reúne HTML, CSS e JavaScript. Abre diretamente no navegador. A pasta `testes` do backup local `Traco-primeira-versao.zip` contém testes em Node.js com simulação de elementos do navegador.

## Como continuar

Confira o estado atual do repositório e compare a versão mais recente com o commit de referência antes de editar. Preserve qualquer trabalho posterior. O arquivo traco-4.html e o pacote traco-github.zip antigos não contêm todas as correções finais. Mantenha a interface em português do Brasil e o uso offline. Salve a planta aberta em JSON antes de recarregar a página. Não publique os desenhos pessoais no repositório.

## Recursos e decisões

- Grade de 30 × 30 m com intervalos de 10 cm, zoom de 50%, 100% e 150%. Cômodos retangulares, paredes ortogonais e ferramenta Diagonal. A área fechada é uma estimativa pelas linhas das paredes, sem descontar espessuras.
- Portas e janelas acompanham a orientação da parede. Com Porta, clicar novamente inverte a abertura. Apagar reconhece folha, arco e vão. Mover / editar permite selecionar uma porta e usar Excluir porta.
- Apagar trecho corta parte de uma parede por arraste com prévia vermelha. Preserva as partes restantes. Recusa cortes sobre portas ou janelas e cortes que removam a parede inteira. Apagar remove objetos inteiros.
- Régua mantém a distância entre dois pontos na planta. Desenho livre faz anotações. Nenhum deles fecha áreas.
- Texto, plantas em vaso, vaso sanitário e menu Móveis com camas, sofá, mesa com cadeiras, poltrona, guarda-roupa, escrivaninha, cadeira, bancadas com e sem pia, fogão, geladeira, TV e escadas reta e em L. O seletor Modelo aparece ao clicar em Móveis. Após inserir, o editor passa para Mover / editar. Permite mover, redimensionar, girar em 90°, duplicar e excluir itens.
- Desfazer e refazer. Salvar projeto baixa JSON editável. Abrir projeto lê o JSON. Exportar PNG gera uma imagem. Não há salvamento automático nem sincronização de desenhos.

## Compatibilidade e testes

As coordenadas são em decímetros. O JSON é uma lista de vetores. O primeiro valor identifica parede (0), porta (2 ou 4), janela (3), item ou texto (5), régua (6) e traço livre (7). Preserve os índices dos modelos e a leitura de arquivos antigos. Examine as funções de desenho e importação antes de alterar os formatos.

Os scripts abaixo ficam no backup local, separado do repositório. Após extrair o ZIP, execute os comandos na raiz da pasta extraída com Node.js.

- node testes/check4.cjs
- node testes/newtest.cjs
- node testes/doors.cjs
- node testes/cuttest.cjs

Os testes simulam interações e verificam a lógica. Confira também no navegador o desenho e a exportação. Casos importantes incluem triângulo de lados 3, 4 e 5 m com área de 6 m², portas em diferentes orientações, corte parcial e restauração com Desfazer. Após publicar, confira a atualização no site em aba separada.

## Próxima etapa

Ainda não foi definida. Pergunte ao usuário o que deseja mudar se ele não tiver indicado a próxima melhoria. Atualize este guia após cada etapa com as decisões, testes, limitações e o novo commit.


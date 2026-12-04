<p align="center"><img src="images/logo.png" alt="Logo do LsnTeX" width="100" /></p>

# LsnTeX

### Suas ideias, do código ao PDF.

Editor LaTeX em português para **Windows e Linux**, com projetos locais, visualização de PDF integrada e uma interface que você pode personalizar para escrever com conforto.

**[Baixar para Windows ou Linux](https://github.com/Ig80r/lsntex-releases/releases/latest)**

![LsnTeX com código LaTeX, explorador de arquivos e PDF lado a lado](images/interface.png)

## Um espaço para escrever e organizar

- **Projetos no seu computador:** crie documentos, abra pastas, importe projetos ZIP ou abra um `.tex` diretamente pelo sistema, sem passar pela seleção de projetos.
- **Editor personalizável:** escolha fonte, tamanho e espaçamento entre linhas, com prévia antes de aplicar. Organize o código com recuo automático, busca, abas e atalhos.
- **Sugestões enquanto escreve:** digite `\begin{figu`, `\begin{t` ou `\begin{equ` e escolha um ambiente completo. Figuras, tabelas, equações e listas já vêm com a estrutura e o fechamento; confirme com Enter ou Tab e use Tab para preencher os campos.
- **Correção ortográfica:** português e inglês, com sugestões e dicionário pessoal para nomes e termos científicos.
- **DOI2Bib:** abra um arquivo `.bib` e converta um DOI ou link em referência BibTeX pelo botão do editor ou pelo menu Inserir. Confira a prévia, personalize a chave de citação e adicione à bibliografia. A consulta é on-line, com aviso em caso de falha de conexão.
- **PDF integrado:** dê dois cliques no PDF para abrir o trecho correspondente no código. Amplie com Ctrl + rolagem, arraste com a mãozinha, selecione e copie texto.
- **Compilação em rascunho:** use a setinha junto a Compilar para escolher o modo draft, com imagens substituídas por caixas. Uma linha discreta no botão acompanha a compilação, e a barra de estado indica a etapa atual.
- **Símbolos à mão:** percorra as categorias com o mouse, incluindo Física com 41 símbolos e operadores para mecânica, eletromagnetismo, termodinâmica e física quântica. Crie também seus próprios dicionários de comandos, com importação e exportação em JSON.
- **Modelos para começar:** artigos, relatórios, apresentações e exemplos de TikZ com figuras de fluidodinâmica.
- **Atualizações por escolha:** receba o aviso de uma nova versão do GitHub e decida quando baixar e instalar.

![Tela inicial para criar projetos, abrir pastas e importar documentos](images/inicio.png)

![Categoria Física com símbolos e operadores na barra do editor](images/fisica.png)

## Do seu jeito

O tema Clássico combina **laranja e verde**. Oceano, Ametista, Grafite e Aurora oferecem outras combinações, com modos claro e escuro. Ajuste o tamanho de toda a interface ou personalize apenas a fonte da digitação.

A nova logo acompanha as cores de cada tema. No **Natal**, o vermelho, o verde e o dourado ganham companhia de um gorrinho na ponta do X e neve animada na tela inicial.

![Tema de Natal com gorrinho na logo e neve na tela inicial](images/natal.png)

Clique em **CÓDIGO LATEX**, acima do editor, para escolher sua fonte e experimentar os ajustes na prévia. Suas preferências ficam salvas para a próxima abertura.

![Escolha de fonte, tamanho e espaçamento com prévia no editor](images/editor.png)

![LsnTeX com a paleta Oceano no modo claro](images/tema-claro.png)

## Downloads

O instalador para Windows tem uma interface em quatro etapas, com escolha de pasta, atalho na área de trabalho e associação de arquivos `.tex`. O editor é instalado sem precisar baixar seus arquivos pela internet; o compilador LaTeX é preparado separadamente, se necessário.

![Instalador do LsnTeX com o visual laranja e verde](images/instalador.png)

| Sistema | Arquivo | Como usar |
| --- | --- | --- |
| Windows | [Instalador x64](https://github.com/Ig80r/lsntex-releases/releases/latest/download/LsnTeX-0.6.0-Instalador-x64.exe) | Instale e abra pelo atalho. |
| Windows | [Portátil x64](https://github.com/Ig80r/lsntex-releases/releases/latest/download/LsnTeX-0.6.0-Portatil-x64.exe) | Baixe e execute, sem instalar o editor. |
| Ubuntu / Debian | [Pacote .deb](https://github.com/Ig80r/lsntex-releases/releases/latest/download/LsnTeX-0.6.0-Linux-amd64.deb) | Instale com o gerenciador de pacotes. |
| Linux | [AppImage x64](https://github.com/Ig80r/lsntex-releases/releases/latest/download/LsnTeX-0.6.0-Linux-x86_64.AppImage) | Permita a execução do arquivo e abra o aplicativo. |

Para instalar o pacote no Ubuntu ou Debian, abra um terminal na pasta do download:

```bash
sudo apt install ./LsnTeX-0.6.0-Linux-amd64.deb
```

O LsnTeX compila os documentos com **MiKTeX ou TeX Live**. No Windows, prepara o MiKTeX automaticamente se nenhum compilador for encontrado e permite instalar os pacotes LaTeX conforme forem necessários. No Linux, o pacote `.deb` recomenda os componentes do TeX Live para os modelos incluídos.

## Comece seu documento

1. Abra o LsnTeX e escolha um modelo, uma pasta existente ou um projeto ZIP.
2. Escreva no editor e organize seus arquivos pelo explorador.
3. Pressione **F5** para compilar e acompanhar o resultado no PDF.

Seus arquivos permanecem em pastas comuns no computador. Para usar OneDrive ou Dropbox, escolha uma pasta já sincronizada pelo serviço.

---

**Projeto independente**, sem vínculo ou afiliação com o UaiTeX ou seus desenvolvedores. [Licença](LICENSE) · [Componentes de terceiros](THIRD-PARTY-NOTICES.txt)

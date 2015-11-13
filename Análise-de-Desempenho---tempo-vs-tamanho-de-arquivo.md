
## Arquivos de teste

### Arquivos de texto

**Sequência de DNA**
  - [dna.50MB](http://pizzachili.dcc.uchile.cl/texts/dna/dna.50MB.gz)
  - [dna.100MB](http://pizzachili.dcc.uchile.cl/texts/dna/dna.100MB.gz)
  - [dna.200MB](http://pizzachili.dcc.uchile.cl/texts/dna/dna.200MB.gz)

**Código fonte**
  - [source.50MB] (http://pizzachili.dcc.uchile.cl/texts/code/sources.50MB.gz)
  - [source.100MB] (http://pizzachili.dcc.uchile.cl/texts/code/sources.100MB.gz)
  - [source.200MB] (http://pizzachili.dcc.uchile.cl/texts/code/sources.200MB.gz)

**Texto em inglês**
  - [english.50MB] (http://pizzachili.dcc.uchile.cl/texts/nlang/english.50MB.gz)
  - [english.100MB] (http://pizzachili.dcc.uchile.cl/texts/nlang/english.100MB.gz)
  - [english.200MB] (http://pizzachili.dcc.uchile.cl/texts/nlang/english.200MB.gz)

### Padrões

Strings:                                                                                    
- **Sequência de DNA**: CATCAT
- **Código fonte**: define
- **Texto em inglês**: number

Texto com padrões por linha:
- **Sequência de DNA**: 

   CATCAT

   TCTGA

   CAGTT

- **Código fonte**: 

  define
  
  static

  struct

- **Texto em inglês**: 
   
  normal

  number

  images


## Ambiente de Teste

Configuração:

- **Sistema operacional**: OS X Yosemite(versão 10.10.5)
- **Processador**: 2.4 GHz Intel Core 2 Duo
- **Memória**: 4GB 1067 MHZ  DDR3 SDRAM


## Metodologia

* Nos testes foram utilizados padrões diferentes mais com mesmo número de caracteres. Isso equivale tanto ao padrão como uma string como quanto um arquivo de padrões com cada linha sendo um padrão;
* O calculo do tempo de execução foi realizado levando em conta o pré-processamento do algoritmo e excluindo o tempo relativo a leitura de cada linha, tentando assim minimizar ruídos referentes a outras funções como leitura de arquivo;
* Para cada linha lida do arquivo e realizada a busca, o tempo foi armazenado e posteriormente formado para um valor total de todas as linhas do arquivo;
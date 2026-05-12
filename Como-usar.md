# 📝 Organizando Parágrafos Estruturados

> **Bem-vindo ao guia do Tac Writer sobre escrita acadêmica estruturada!** Este guia o ajuda a organizar suas ideias em parágrafos claros e bem estruturados usando componentes específicos.

---

## 📝 Visão Geral: Os Blocos de Construção

O Tac Writer utiliza cinco componentes essenciais para ajudar você a criar parágrafos organizados e acadêmicos:

| Componente | Objetivo | Quando Usar |
|-----------|----------|------------|
| **Introdução** | Abre um novo parágrafo com uma declaração clara do tema | Início de cada novo parágrafo |
| **Argumento** | Desenvolve e explica suas ideias | 1-2 vezes por parágrafo |
| **Citação** | Apresenta citações diretas (4+ linhas) | Ao citar fontes extensas |
| **Retomada Argumentativa** | Continua ideias complexas em parágrafos subsequentes | Quando uma ideia precisa de múltiplos parágrafos |
| **Conclusão** | Finaliza e resume sua discussão | Término de um pensamento completo |

---

## 🧩 Detalhes dos Componentes

### 🎯 Introdução
**Use para:** Cada começo de um novo parágrafo

Neste campo você deve dizer em poucas palavras sobre o que trata este parágrafo. Pense nela como o título do seu parágrafo – deve indicar aos leitores o que esperar.

---

### 💡 Argumento
**Use para:** Desenvolver a ideia do seu parágrafo

Para que não se torne cansativo para o leitor, cada parágrafo deve conter **1 a 2 campos de Argumento**. É aqui que você expande suas ideias e fornece raciocínio.

> **💡 Dica:** Para citações indiretas, sempre use a caixa Argumento. Citações indiretas também devem conter ao final delas Autor/Ano/Página entre parênteses.

---

### 📖 Citação
**Use para:** Citações diretas com 4 linhas ou mais

Para citações diretas de até três linhas, não há necessidade de formatação especial; neste caso, faça a citação dentro de Argumento.
Todas as citações devem conter no final delas Autor/Ano/Página entre parênteses.
Criamos um catálogo de referências para citação, isso pode ser conferido em [Funções Adicionais](https://github.com/narayanls/tac-writer/wiki/Fun%C3%A7%C3%B5es-Adicionais).

---

### 🔗 Retomada Argumentativa
**Use para:** Começo de um novo parágrafo diretamente conectado ao anterior

Este componente é essencial quando você não possui uma Conclusão ainda, mas precisa continuar desenvolvendo uma ideia complexa.

> **⚠️ Nota Importante:**  
> Às vezes, explicar um conceito ou elaborar uma ideia não pode ser finalizado em um único parágrafo, dada sua complexidade. Nestes casos, um parágrafo pode terminar com a caixa Argumento e no novo parágrafo inicia-se com Retomada Argumentativa, usando palavras-chave que indicam claramente que o parágrafo sendo iniciado é uma continuação do anterior.

---

### ✅ Conclusão
**Use para:** Finalizar uma ideia

**Use palavras-chave** para indicar que você está concluindo a discussão (ex: "portanto", "assim", "em conclusão").

---

## 📤 Exportação
No Tac Writer cada modelo de projeto possui formatos de exportações diferentes. Por exemplo, no modelo **Ensaio LaTex**, é possível exportar no formato `.tex`.

As exportações em `.odt` e `.pdf` usam normas gerais da **ABNT**.

---

## 🧮 Ensaio LaTeX

**Use para:** Escrever documentos acadêmicos com fórmulas matemáticas, equações e símbolos científicos.

O Ensaio LaTeX é um modo especializado voltado para a área de Exatas, permitindo que você utilize toda a potência da linguagem LaTeX para criar equações profissionais, fórmulas complexas e documentos científicos bem formatados.

### 📝 Criando um Ensaio LaTeX

Ao criar um novo Ensaio LaTeX, você tem acesso a todos os componentes padrão (Introdução, Argumento, Citação, Retomada Argumentativa e Conclusão) com a adição de um recurso poderoso:

**🔬 Caixa de Diálogo "Equação LaTeX"** - Insira o código LaTeX desejado para gerar equações e fórmulas.

Basta colocar o seu código LaTeX nesta caixa e o aplicativo entenderá que é LaTex automaticamente. Alguns exemplos:

- `E = mc^2` (Equação de Einstein)
- `\frac{\partial f}{\partial x} = 0` (Derivada parcial)
- `\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}` (Integral definida)

---

### 💾 Exportando seu Projeto

Ao finalizar seu Ensaio LaTeX, você pode exportar o projeto completo clicando no menu **"hambúrguer"** (☰) e selecionando a opção de exportar como arquivo **.tex**.

> **📌 Nota Importante:**  
> O Tac Writer **não compila** arquivos `.tex` — apenas os gera. Nosso objetivo é ajudá-lo a escrever melhor. Você pode compilar o arquivo exportado em qualquer aplicação dedicada a LaTeX, como:
> - **TeXstudio** - Editor LaTeX gratuito e completo
> - **Overleaf** - Plataforma online colaborativa para LaTeX

---

### 🔗 Recursos Úteis para Aprender LaTeX

Aqui estão links recomendados para aprender os principais comandos e sintaxe LaTeX:

- [Portalnd CC - LaTeX Guide](https://www.pcc.edu/instructional-support/accessibility/mathscience/latex/) - Guia completo de LaTeX em inglês
- [Overleaf - Aprender LaTeX](https://pt.overleaf.com/learn/latex/Commands) - Documentação interativa e em português
- [Wikipedia - Guia de Edição de Fórmulas TeX](https://pt.wikipedia.org/wiki/Ajuda:Guia_de_edi%C3%A7%C3%A3o/F%C3%B3rmulas_TeX) - Referência rápida de comandos TeX

---

## 💻 Ensaio T.I.

**Use para:** Escrever documentação técnica ou trabalhos acadêmicos que exigem a inserção de trechos de código-fonte.

O Ensaio T.I. é um modo especializado voltado para a área de Tecnologia e Computação, permitindo que você alterne fluidamente entre a escrita acadêmica narrativa e a apresentação de blocos de código de programação formatados de maneira distinta.

### 📝 Criando um Ensaio T.I.

Ao criar um novo Ensaio T.I., você tem acesso a todos os componentes padrão (Introdução, Argumento, Citação, Retomada Argumentativa e Conclusão) com a adição de um componente essencial:

**⌨️ Caixa de Diálogo "Bloco de Código"** - Uma área dedicada para digitar seus algoritmos e scripts.

Ao adicionar um Bloco de Código, o editor muda automaticamente para uma fonte monoespaçada (estilo máquina de escrever), adiciona um fundo destacado e **desativa o corretor ortográfico** naquele trecho, evitando que o editor marque variáveis e funções como erros de português. Você pode inserir qualquer linguagem, por exemplo:

- `print("Olá Mundo")` (Python)
- `sudo apt update && sudo apt upgrade` (Comandos de Terminal/Bash)
- `SELECT * FROM clientes WHERE id = 1;` (Consultas SQL)

---
### 💾 Exportando seu Projeto

O Ensaio T.I. possui as opções de exportação mais versáteis do aplicativo. Ao clicar no menu **"hambúrguer"** (☰), você pode escolher:

1.  **Markdown (.md):** Padrão da indústria para documentação (GitHub, GitLab). O código é exportado formatado entre crases triplas (` ``` `).
2.  **OpenDocument (.odt):** Para abrir no LibreOffice ou Qualquer outra suíte office. O código é exportado com um estilo visual próprio (`CodeBlock`), mantendo a fonte monoespaçada e o fundo cinza para se destacar do texto comum.
3.  **LaTeX (.tex):** O código é encapsulado automaticamente no ambiente `lstlisting` (usando o pacote `listings`), garantindo uma renderização profissional em documentos PDF gerados posteriormente.

> **📌 Nota Importante:**  
> O Tac Writer é um assistente de escrita, **não uma IDE**. Ele **não executa nem compila** o código inserido nos blocos. O objetivo é a formatação e estruturação do texto explicativo ao redor do código. Para testar se seus scripts funcionam, recomenda-se usar ferramenta dedicada como:
> - **VS Code/Code-OSS** - Para desenvolvimento geral.

---

## ✊ Arrastar e Mover

Tenha controle total sobre o seu espaço de trabalho. No **Tac Writer**, as caixas de diálogo não são estáticas; você tem a liberdade de organizá-las exatamente onde desejar.

**Como funciona:**

1. **Clique e segure** no botão de grid de uma caixa de diálogo;
<img width="198" height="112" alt="Captura de tela de 2026-02-02 09-05-52" src="https://github.com/user-attachments/assets/240f351b-d7e2-4951-b2bc-40cb92510c04" />

2. **Arraste** o elemento para a posição que melhor se adapta ao seu fluxo;
3. **Solte** para fixar o card no novo local.

<div align="left">
<img width="702" height="457" alt="Captura de tela de 2026-02-02 09-02-02" src="https://github.com/user-attachments/assets/97cbf518-25bf-4163-8acd-b15bbf7d85c1" />

</div>

---

## ➕ Criar Novo Parágrafo Entre Parágrafos Existentes
A partir da versão 1.4.4 do Tac Writer, é possível adicionar uma nova caixa de diálogo (de qualquer tipo) entre caixas existentes. Isso é importante pois permite que o usuário retome o início ou meio de um projeto e adicione novas ideias, sem precisar arrastar uma caixa de diálogo do final para o começo.

**Como funciona:**

Clique no botão de inserção localizado na barra inferior da caixa de diálogo após a qual deseja adicionar o novo parágrafo;

<div align="left">
<img width="381" height="202" alt="Captura de tela de 2026-05-12 10-10-01" src="https://github.com/user-attachments/assets/cb7a44a0-a357-4f12-848b-0e925157a580" />
</div>

Escolha o tipo de caixa de diálogo que deseja inserir;

Pronto! A nova caixa será criada logo abaixo da atual.

---

## 🔄 Transformar Uma Caixa de Diálogo em Outra
A partir da versão 1.4.4 do Tac Writer, é possível transformar uma caixa de diálogo em outra. Por exemplo, suponhamos que você tenha escrito um argumento logo após uma citação e depois, ao rever o texto, prefira que este argumento seja o início de um novo parágrafo. Basta clicar no botão indicado e alterar para Introdução ou Retomada de argumento.

**Como funciona:**

Clique no botão que indica o tipo atual da caixa de diálogo (ex.: "Argumento");

<div align="left">
<img width="381" height="202" alt="Captura de tela de 2026-05-12 10-09-46" src="https://github.com/user-attachments/assets/aa16e200-8f7d-4f59-ace0-92cfa62b8308" />
</div>

Selecione o novo tipo desejado no menu que será exibido;

Pronto! O conteúdo será mantido, apenas o tipo da caixa será alterado, com a formatação específica.

---

## 🖥️ Ajustes de Interface

Adapte o ambiente de escrita ao seu estilo. O **Tac Writer** permite personalizar a exibição dos elementos para que você tenha exatamente a área de visualização que precisa, garantindo maior foco e conforto.

**Como funciona:**

1. **Gerencie a Lista de Projetos:** Você tem a liberdade de **ocultar** ou **redimensionar** a barra lateral para ganhar mais espaço de trabalho;
<img width="266" height="94" alt="show-hide" src="https://github.com/user-attachments/assets/efe42ee5-0892-4e61-ab15-13636509fe98" />

2. **Modo Foco:** Para uma imersão completa, pressione a tecla de atalho **F11** e ative o modo **Tela Cheia**.
<div align="left">
<img width="690" height="200" alt="exemplo-fullscreen" src="https://github.com/user-attachments/assets/75cbbfd2-43ea-46d5-8963-1b824f91c562" />

</div>

***

## 💡 Dicas Profissionais

```
✏️ Dica de Flexibilidade
Você pode separar Argumento em duas Caixas de Diálogo de Argumento, 
se ficar mais fácil reler ou encontrar uma parte específica.
```

```
🎓 Dica Acadêmica
Prefira utilizar palavras de transição ao iniciar uma Retomada Argumentativa ou Conclusão, assim mantendo o fluxo e coerência.
```


```
💾 Dica de Exportação
O formato PDF não lida diretamente com notas de rodapé, lidando apenas quando um texto é convertido para PDF. Por conta disto, recomenda-se exportar ODT sempre que seu texto usar notas de rodapé.
```

---

## 🚀 Começando

Pronto para organizar sua escrita? Comece por:

1. **Área de atuação** - Usará LaTex, Código ou apenas texto e imagem?
1. **Identificando seu tema principal** - Sobre o que seu parágrafo discutirá?
2. **Escolhendo os componentes certos** - Ideia simples ou argumento complexo?
3. **Seguindo a estrutura** - Introdução → Argumento(s) → Conclusão
4. **Usando Retomada Argumentativa** - Quando ideias abrangem múltiplos parágrafos

---

<div align="center">

**Feliz Escrita! ✍️**

*Para mais informações sobre Tac Writer, visite nossa [documentação](#) ou [entre em contato com suporte](#).*

</div>
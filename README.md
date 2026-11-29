## Engenharia de Software Seguro

### Trabalho da Disciplina PGC308F - Grupo 1

---

### 1. Descrição

* **Objetivo**: Repositório para centralizar a documentação das etapas exigidas para o trabalho final.

* **Nome do grupo**: Grupo 1.

* **Membros do grupo**: Alexandre, Bruno, Carlos e Rocha.

---

### 2. Estrutura do Repositório

* O documento [servico.md](docs/servico.md) descreve com detalhes o funcionamento do case usado para este trabalho. Também possui um diagrama high-level da arquitetura para ajudar a identificar os componentes principais. Portanto, dúvidas relacionadas a funcionalidades e arquitetura podem ser sanadas neste documento.

* O documento [requisitos.md](docs/requisitos.md) possui a listagem dos requisitos funcionais e não funcionais. 

* A pasta [requisitos funcionais](docs/requisitos%20funcionais) contém os casos de uso: um arquivo por requisito funcional, com o diagrama de sequência das interações entre os componentes do serviço. O [README](docs/requisitos%20funcionais/README.md) da pasta reúne convenções, premissas e índice.

* As imagens ficam em [resources/diagramas](resources/diagramas) e [resources/mockups](resources/mockups). A fonte dos diagramas é o bloco mermaid de cada arquivo em `docs/requisitos funcionais/`; a fonte das telas é [mockups](mockups)/*.html. Elementos marcados com `data-rqf="RQFn"` geram a variante da tela com destaque daquele requisito. Para regerar após uma alteração:

```
npm install
npm run diagramas
npm run mockups
```

**Para navegar sobre as etapas exigidas na descrição do trabalho, siga os links abaixo**:

* O documento [etapa1-modelagem-ameacas.md](docs/etapa1-modelagem-ameacas.md) possui a modelagem das ameaças utilizando o framework STRIDE.
* O documento [etapa2-analise-de-risco.md](docs/etapa2-analise-de-risco.md) possui o levantamento e classificação dos riscos.
* O documento [etapa2-tratamento-de-risco-nist.md](docs/etapa2-tratamento-de-risco-nist.md) possui o plano de tratamento dos riscos com o NIST CSF 2.0, o risco residual e a ordem de implementação.
* O documento [etapa3-arquitetura-segura.md](docs/etapa3-arquitetura-segura.md) possui os requisitos de segurança, as vulnerabilidades catalogadas, o diagrama da arquitetura segura e as decisões de arquitetura.
* O documento [etapa4-codigo-seguro.md](docs/etapa4-codigo-seguro.md) possui as duas práticas de código seguro, com os testes definidos antes da implementação, o código e as referências da OWASP. O código executável, com backend Java e interface estática, fica em [prototipo](prototipo), e o [README](prototipo/README.md) da pasta explica como executar.
* O documento [etapa5-verificacao-vulnerabilidades.md](docs/etapa5-verificacao-vulnerabilidades.md) possui a sessão de verificação do protótipo com o ZAP, as evidências em [evidencias/etapa-5](evidencias/etapa-5) e a análise de três achados com as correções propostas.
* O documento [etapa6-deteccao-de-intrusoes.md](docs/etapa6-deteccao-de-intrusoes.md) possui o conceito de detecção de intrusões, a diferença entre prevenir e detectar, os eventos que o serviço deveria registrar, as regras de detecção e a resposta ao alerta.
* O documento [etapa7-pipeline-devsecops.md](docs/etapa7-pipeline-devsecops.md) possui a descrição da pipeline de DevSecOps sugerida para o case.
* A pasta [artigo](artigo) tem o artigo no template SBC, espelho do projeto no Overleaf: [main.tex](artigo/main.tex), bibliografia, template, figuras e o [PDF compilado](artigo/main.pdf).

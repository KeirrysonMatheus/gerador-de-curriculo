# Gerador de Currículos

Aplicação web para criar currículos completos direto no navegador, sem cadastro e sem servidor. Nasceu de um problema real: minha avó queria montar um currículo e não sabia por onde começar — então fiz uma ferramenta simples o bastante para ela usar sozinha.

**▶ Use agora: https://keirrysonmatheus.github.io/gerador-de-curriculo/**

## O que faz

- **CRUD completo** de seções e itens: adicionar, editar, reordenar (arrastando ou pelas setas) e remover experiências, formação, habilidades e seções personalizadas
- **Pré-visualização em tempo real** da folha A4 enquanto você digita, com zoom
- **Personalização**: cor de destaque, fonte, tamanho, espaçamentos, margens e formato de data
- **Exportação em PDF** com texto selecionável (pela impressão do navegador)
- **Exportar/importar dados em JSON** para continuar depois ou fazer backup
- **Análise de compatibilidade ATS**: nota de leitura, categorias, o que melhorar e o que o filtro entendeu do currículo, com comparação opcional com a descrição da vaga — usando o motor aberto [@veriworkly/ats-engine](https://github.com/VeriWorkly/ats-engine) (MIT), rodando 100% no navegador
- **Salvamento automático** no navegador (localStorage) — nada sai do seu computador
- Interface em português, responsiva, com abas no celular

## Como usar

Abra o `index.html` no navegador. Não precisa instalar nada nem de internet depois do primeiro carregamento das fontes.

Para gerar o PDF: botão **Exportar PDF**, escolha "Salvar como PDF" e desmarque "Cabeçalhos e rodapés".

## Tecnologias

HTML, CSS e JavaScript puro, sem build e sem dependências de framework. A análise ATS usa o pacote `@veriworkly/ats-engine` 0.22.0 (licença MIT, empacotado em `ats-engine.js` com os pacotes de idioma). Desenvolvido com apoio de IA (Claude Sonnet), com revisão e testes manuais do fluxo completo: criar, editar, reordenar, exportar e importar.

## Autor

Keirryson Matheus — [GitHub](https://github.com/KeirrysonMatheus) · [LinkedIn](https://www.linkedin.com/in/keirrysonmatheus)

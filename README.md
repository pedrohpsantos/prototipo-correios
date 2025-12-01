# 📦 Correios - Nova Experiência Digital (Protótipo)

![Status](https://img.shields.io/badge/Status-Concluído-success)
![Focus](https://img.shields.io/badge/Focus-UX%2FUI%20%26%20Performance-blue)


> Um redesign funcional e otimizado do portal dos Correios, focado na resolução de dores reais dos usuários identificadas através de pesquisa estatística.

## 🎯 Sobre o Projeto

Este projeto é um **protótipo de alta fidelidade** desenvolvido como parte de um estudo de Engenharia de Software e Usabilidade. 

A proposta nasceu de uma pesquisa quantitativa onde identificamos que os usuários sofriam com **poluição visual**, **dificuldade de navegação** e **falta de feedback em erros**. O objetivo foi criar uma Single Page Application (SPA) que resolvesse esses problemas mantendo a identidade visual da instituição.

### 📊 Base da Solução (Dados Reais)
O design foi guiado por métricas coletadas (Alpha de Cronbach: 0.78):
* **Problema:** Usuários relatavam "tentativa e erro" para achar menus.
    * **Solução:** Menu simplificado e Grid de Acesso Rápido.
* **Problema:** Alta taxa de erro na digitação de códigos.
    * **Solução:** Input inteligente com validação Regex e feedback visual imediato.

## ✨ Funcionalidades Principais

* **🔍 Rastreamento Inteligente:** Campo de busca único que detecta automaticamente se o usuário digitou um Código de Rastreio, CPF ou CNPJ.
* **📱 Interface Responsiva:** Layout mobile-first com menu hambúrguer funcional e áreas de toque otimizadas.
* **🚀 Navegação SPA:** Troca de telas instantânea (Rastreio, Calculadora, CEP, Agências) sem recarregamento da página.
* **🛡️ Validação em Tempo Real:** Máscaras de input e feedbacks visuais (verde/vermelho) para guiar o usuário.
* **🔄 Logística Reversa:** Fluxo simplificado para geração de códigos de devolução.
* **♿ Acessibilidade:** Uso de tags semânticas e `aria-labels` para leitores de tela.

## 🛠️ Tecnologias Utilizadas

* **HTML5 Semântico**: Estrutura e acessibilidade.
* **Tailwind CSS**: Estilização utilitária para prototipagem rápida e consistente.
* **JavaScript (ES6+)**: Lógica de SPA, consumo de dados assíncrono (`fetch`) e manipulação de DOM.
* **Phosphor Icons**: Biblioteca de ícones leve e moderna.
* **Inputmask**: Biblioteca para máscaras de CPF e CEP.

## 📂 Estrutura do Projeto

```text
/
├── assets/
│   └── img/
│       ├── correios-logo.png
│       └── correios-logo-top.png
├── data/
│   ├── tracking.json       # Mock da API de rastreamento
│   └── meus-objetos.json   # Mock da API de busca por CPF
├── index.html              # Aplicação completa
└── README.md               # Documentação
````

## 🚀 Como Executar

Este projeto utiliza requisições assíncronas (`fetch`) para simular uma API. Por políticas de segurança dos navegadores (CORS), **ele não funcionará corretamente se aberto diretamente pelo arquivo (file://)**.

Você precisa de um servidor local simples.

### Opção 1: VS Code (Recomendado)

1.  Instale a extensão **Live Server**.
2.  Clique com o botão direito no `index.html`.
3.  Selecione **"Open with Live Server"**.

### Opção 2: Python

Se tiver Python instalado, abra o terminal na pasta do projeto e rode:

```bash
python -m http.server
```

Acesse `http://localhost:8000` no navegador.

## 🧪 Cenários de Teste (Mocks)

Para validar as funcionalidades, utilize os dados simulados abaixo:

### Rastreamento

  * `SS123456789BR`: ✅ Objeto Entregue (Fluxo completo)
  * `AA987654321BR`: 🚚 Em Trânsito
  * `TX123456789BR`: 🔎 Fiscalização Aduaneira (Importação)
  * `RT123456789BR`: 🏪 Aguardando Retirada (Amarelo)
  * `DV987654321BR`: ↩️ Devolvido ao Remetente

### Busca por Documento

  * **CPF:** `123.456.789-00` (Retorna lista com múltiplos objetos)


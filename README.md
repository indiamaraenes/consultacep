# Consulta CEP

Aplicação web simples para consultar um CEP e preencher automaticamente os campos de endereço do formulário, usando a API pública ViaCEP. Ao digitar o CEP e sair do campo, a aplicação busca os dados do endereço e preenche logradouro, bairro, localidade e UF.

## Como usar

1. Abra o arquivo `index.html` em um navegador web.
2. Digite o CEP no campo correspondente.
3. Saia do campo (o evento `blur` dispara a consulta) e aguarde a resposta da API ViaCEP.
4. Observe o preenchimento automático dos campos de logradouro, bairro, localidade e UF.

É preciso ter conexão com a internet, pois a consulta é feita à API ViaCEP e o Bootstrap é carregado por CDN.

## Como funciona

- O arquivo `js/script.js` seleciona o campo de CEP (`#cep`) e escuta o evento `blur` desse campo.
- Ao sair do campo, o script remove o hífen do CEP e faz uma requisição `fetch` para `https://viacep.com.br/ws/<cep>/json/`.
- A função `showData` percorre os dados retornados pela API e preenche cada campo do formulário cujo `id` corresponde a uma chave da resposta (por exemplo, `logradouro`, `bairro`, `localidade` e `uf`).
- Se a requisição falhar, o erro é registrado no console do navegador.

## Tecnologias utilizadas

- **HTML5** (`index.html`): estrutura da página e formulário de consulta CEP.
- **CSS3** (`css/style.css`): estilização da página, com contêiner centralizado, formatação do formulário e estilo do título.
- **JavaScript (ES6+)** (`js/script.js`): consulta à API ViaCEP com `fetch` e preenchimento automático dos campos.
- **Bootstrap 4.0.0 (CDN)**: estilos e componentes da interface.
- **API ViaCEP** (`https://viacep.com.br`): consulta das informações de endereço por CEP.

## Estrutura do projeto

```plaintext
├── index.html      # Página com o formulário de consulta CEP
├── css/
│   └── style.css   # Estilos da página
├── js/
│   └── script.js   # Consulta à API ViaCEP e preenchimento dos campos
└── README.md       # Documentação do projeto
```

## Como executar

Não há instalação nem build: basta abrir o arquivo `index.html` no navegador, com conexão à internet.

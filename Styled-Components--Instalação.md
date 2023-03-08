Instalação:

# with npm
npm install --save styled-components


# with yarn
yarn add styled-components

->Observação com Yarn: Se você usar um gerenciador de pacotes como yarn que suporta o campo package.json "resoluções", também recomendamos que você adicione uma entrada correspondente ao intervalo de versão principal. Isso ajuda a evitar toda uma classe de problemas que surgem de várias versões de componentes estilizados sendo instalados em seu projeto.

{
  "resolutions": {
    "styled-components": "^5"
  }
}

É altamente recomendado (mas não obrigatório) usar também o plug-in Babel. Ele oferece muitos benefícios, como nomes de classe mais legíveis, compatibilidade de renderização do lado do servidor, pacotes menores e muito mais.


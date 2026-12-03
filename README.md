# Ficha de Atendimento — Previ Rápido

Formulário da ficha de atendimento (versão completa e Pensão por Morte) para preencher no celular ou no computador e salvar em PDF.

Acesse: https://givagoengvendas-del.github.io/ficha-previ-rapido/

- Funciona direto no navegador (Chrome, Safari), sem login.
- Nada é enviado nem guardado em servidor: o que se digita fica só no aparelho e some ao fechar a aba. O PDF salvo é o registro.
- Não digite a senha do Meu INSS no formulário.

O PDF sai no formato da ficha física da Previ Rápido (completa ou Pensão por Morte), com as respostas escritas nos campos e uma folha de continuação para o que não couber.

Gerador de PDF: pdf-lib 1.17.1 (licença MIT), embutido no `index.html`.

## Passar a ficha da recepção para o atendimento

A recepção preenche as seções A, B e D (marcadas "Recepção") e toca em **Enviar link**. Os dados vão dentro do link, depois do `#`: essa parte não é enviada ao servidor do site, então nada fica guardado. Quem abre o link vê a ficha preenchida e continua.

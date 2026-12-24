# Gerenciador de Contatos

Aplicação React para cadastrar contatos e ver cada um no mapa. Feita em janeiro de 2025 como teste técnico para uma vaga de desenvolvedor React.

![Lista de contatos e mapa](public/contatos-mapa.png)

## Funcionalidades

- Cadastro e login, com rotas protegidas.
- Adicionar, editar e excluir contatos.
- Preenchimento do endereço a partir do CEP, com o ViaCEP.
- Busca das coordenadas do endereço, com o PositionStack.
- Localização do contato no Google Maps, com marcador e estilo próprios.
- Filtros por nome e por endereço.

## Tecnologias

React 18, Material UI, React Router, Axios, Google Maps, PositionStack e ViaCEP.

## Rodando localmente

```bash
git clone https://github.com/luigibreda/uex-contact-manager.git
cd uex-contact-manager
npm install
npm start
```

O mapa e as coordenadas precisam de chaves suas do Google Maps e do PositionStack, configuradas em `src/components/Contact/ContactList.js`.

## Telas

| Login | Cadastro |
| --- | --- |
| ![Login](public/tela-login.png) | ![Cadastro](public/tela-registro.png) |

| Contatos | Novo contato |
| --- | --- |
| ![Contatos](public/tela-contatos.png) | ![Novo contato](public/modal-contato.png) |

## Limitações

Não há backend: usuários, senhas e contatos ficam no LocalStorage do navegador, sem criptografia. Isso serve para a demonstração, não para produção.

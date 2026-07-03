# Relatório de Testes de Software

Este relatório documenta os casos de teste executados para garantir a qualidade, responsividade, acessibilidade e pleno funcionamento do Portfólio Profissional, conforme os requisitos estabelecidos na disciplina.

## Casos de Teste (CT)

| ID   | Funcionalidade              | Resultado Esperado                                                                                 | Status   |
| :--- | :-------------------------- | :------------------------------------------------------------------------------------------------- | :------- |
| CT01 | Navegação Principal (Menu)  | A página deve rolar suavemente (*smooth scroll*) para a respectiva seção ao clicar em um link.      | Aprovado |
| CT02 | Responsividade Mobile       | O menu deve se transformar em um *hamburger icon* e o layout adaptar-se a telas pequenas.           | Aprovado |
| CT03 | Links de Repositórios e App | Ao clicar nos links "Ver App" ou "GitHub" dos cards, uma nova aba deve abrir direcionando ao link.  | Aprovado |
| CT04 | Links Externos (Contato)    | Os links de LinkedIn e GitHub no rodapé/contato devem abrir os respectivos perfis em nova aba.      | Aprovado |
| CT05 | Contadores Animados (Dash)  | Ao rolar a página até a seção Dashboard, os números devem animar de 0 até o valor alvo definido.   | Aprovado |
| CT06 | Interface do Usuário (UI)   | Hover effects em botões e cards de projeto devem ser exibidos de forma fluída e consistente.        | Aprovado |
| CT07 | Formulário de Contato       | Envio sem preencher todos os campos deve disparar um alerta exigindo o preenchimento.               | Aprovado |
| CT08 | Envio de Formulário         | Envio com todos os campos preenchidos deve disparar um *alert* de sucesso e limpar o formulário.    | Aprovado |
| CT09 | Compatibilidade de Browsers | O site deve carregar e exibir os elementos corretamente no Google Chrome, Firefox e Edge.           | Aprovado |

## Observações Gerais
- Todos os testes de integração visual foram concluídos com sucesso.
- O *Dark Theme* foi implementado de forma harmoniosa utilizando o CSS nativo (Vanilla CSS) com variáveis, cumprindo as exigências de "Design Premium".
- A aplicação encontra-se performática e responsiva em dispositivos simulados (iPhone SE, Pixel 5 e iPad Air).

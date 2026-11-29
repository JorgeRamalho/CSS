# CSS em Folhas

Escola de CSS no navegador para quem quer ir do seletor à identidade visual, com aulas, exercícios e prática.

🌐 **Site:** [https://css3-scholl.vercel.app/](https://css3-scholl.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/CSS](https://github.com/JorgeRamalho/CSS)

## Sobre

O CSS em Folhas é um portal de estudos em que o HTML organiza o conteúdo e o CSS define a identidade visual: cor, ritmo, layout e hierarquia. O aluno se matricula, acompanha o próprio progresso, assiste à trilha de doze aulas e pratica no laboratório. O site é estático, sem servidor de aplicação, e o progresso fica salvo no `localStorage` do navegador.

## Funcionalidades

- Matrícula com consulta de CEP, conferência de e-mail e senha, e protocolo gravado neste navegador
- Área do aluno com perfil, XP, nível, conquistas, anotações e foto
- Sala de aula com doze vídeos, do iniciante à conclusão, e registro de aula concluída
- Jornada com curva de aprendizado, questionários por nível e laboratório para testar declarações CSS ao vivo
- Página inicial com palco 3D, atmosfera de técnicas CSS3 e estúdio que mostra artes feitas só com CSS
- Download da apostila de referência CSS3 e barra de status com as variáveis do tema

## Tecnologias

- HTML, CSS e JavaScript, sem framework e sem empacotador
- npm, com o script de desenvolvimento usando `serve` na porta 4173
- Playwright para a auditoria do site
- Google Fonts na tipografia
- API ViaCEP no formulário de matrícula
- Vídeos do YouTube na sala de aula

## Como executar

```bash
git clone https://github.com/JorgeRamalho/CSS.git
cd CSS
npm install
npm run dev
```

O portal abre em `http://127.0.0.1:4173`. A auditoria do site roda com `npm test`.

## Estrutura do projeto

A documentação extra está em [`docs/`](docs/).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página inicial do portal |
| `pages/` | Matrícula, área do aluno, sala de aula e jornada |
| `css/` | Folhas de estilo: tokens, layout, componentes e efeitos |
| `js/` | Scripts da interface, carregados direto pelo HTML |
| `data/` | JSON com as técnicas da atmosfera CSS3 |
| `docs/` | Documentação de produto e de engenharia |
| `tests/` | Auditoria do site com Playwright |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.

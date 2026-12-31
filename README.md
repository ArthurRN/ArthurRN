<!-- ===================== CABEÇALHO ===================== -->
<p align="center">
  <img width="100%" alt="Arthur Neves · Engenharia de Software · Backend, Mobile e IA aplicada" src="./assets/banner.svg">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/arthurrn/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-arthurrn-EA580C?style=flat-square&logo=linkedin&logoColor=white&labelColor=1C1917"></a>
  <a href="mailto:rn.galucio@gmail.com"><img alt="E-mail" src="https://img.shields.io/badge/E--mail-rn.galucio%40gmail.com-EA580C?style=flat-square&logo=gmail&logoColor=white&labelColor=1C1917"></a>
</p>

<!-- ===================== SOBRE MIM ===================== -->
## 👋 Sobre mim

- 🎓 Estudante de **Engenharia de Software** no Centro Universitário FAMETRO (conclusão prevista em 2028).
- 🚀 Desenvolvo o **Study Flow**, um app Android para aprender vocabulário em inglês com IA, hoje em **beta fechado**. Cuido do app, da API, do banco e do servidor.
- 🧪 Gosto de software que se prova: testes automatizados, técnicas de caixa-preta (partição por equivalência e valor-limite), requisitos documentados e rastreabilidade.
- 🐧 Publico o que construo: servidor Linux, Docker Compose e HTTPS com Caddy.

<!-- ===================== PROJETO PRINCIPAL ===================== -->
## 🚀 Em destaque: Study Flow

![Status](https://img.shields.io/badge/status-beta_fechado-EA580C?style=flat-square&labelColor=1C1917)
![Plataforma](https://img.shields.io/badge/plataforma-Android-EA580C?style=flat-square&logo=android&logoColor=white&labelColor=1C1917)
![Código](https://img.shields.io/badge/c%C3%B3digo-privado-EA580C?style=flat-square&logo=github&logoColor=white&labelColor=1C1917)

App Android que transforma **textos, PDFs e fotos** em cartões de vocabulário em inglês com IA e agenda as revisões no momento certo. Produto que estou criando do zero: **app, API, banco de dados e deploy**.

<table>
<tr>
<td width="33%" valign="top">

**🤖 IA no servidor**<br>
Gemini chamado só pela API, com limites de uso e custo, e resultado da correção conferido no servidor

</td>
<td width="33%" valign="top">

**📸 Importação inteligente**<br>
Texto, PDF ou foto; a IA avisa se a imagem está desfocada ou escura

</td>
<td width="33%" valign="top">

**🧠 Prática com as suas palavras**<br>
Frases geradas a partir do seu vocabulário, correção explicada em português e revisão espaçada (FSRS)

</td>
</tr>
<tr>
<td width="33%" valign="top">

**🎯 Sugestões por nível**<br>
Palavras sugeridas de A1 a C2 (listas CEFR-J e Octanove) para quem ainda tem pouco vocabulário

</td>
<td width="33%" valign="top">

**🏆 Desafios e ranking**<br>
Desafios diários, semanais e mensais, níveis e ranking opcional com apelido

</td>
<td width="33%" valign="top">

**🧪 Engenharia de verdade**<br>
CI em cada pull request, lint zerado e 26 especificações com critérios de aceitação

</td>
</tr>
</table>

![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

<details>
<summary><b>Ver arquitetura completa e experimento com IA local</b></summary>
<br>

| Camada | O que eu construí |
| --- | --- |
| **App** | React Native (Expo) + TypeScript |
| **API** | REST em Hono (Node.js), PostgreSQL com Drizzle ORM, validação com Zod, login por e-mail/senha e Google (Better Auth) |
| **IA** | Google Gemini chamado só pelo servidor, com limites de uso e custo e registro de cada chamada |
| **Importação** | Texto, PDF e foto; a foto passa por IA multimodal que também avalia a qualidade da imagem |
| **Prática** | Escrita (PT → EN), tradução (EN → PT) e escrita guiada em 20 temas, com revisão espaçada pelo algoritmo FSRS |
| **Sugestões** | Palavras por nível a partir das listas CEFR-J (A1 a B2) e Octanove (C1 e C2), sem IA |
| **Gamificação** | Desafios, XP calculado só no servidor, níveis e ranking opcional com apelido sorteado |
| **Infra** | Servidor Linux em nuvem, Docker Compose, HTTPS com Caddy e painel interno de uso e custos |
| **Qualidade** | CI no GitHub Actions nos dois repositórios (tipos, testes do app, migrações e regressão da API com Gemini falso) e, no app, lint travado em zero |
| **Processo** | Desenvolvimento guiado por especificação: 26 specs com critérios de aceitação, ADRs, SDD, modelo de ameaças, levantamento LGPD e mudanças sempre por pull request |

**Experimento:** comparei um modelo local (qwen3:8b via Ollama) com o Gemini 3.5 Flash-Lite em 62 casos rotulados: 85% × 78% de aprovação e tempo mediano de 1,6 s × 3,9 s. O experimento ficou num ramo separado e não foi para produção.
</details>

<!-- ===================== OUTROS PROJETOS ===================== -->
## 📂 Outros projetos

| Projeto | Sobre | Minha parte | Stack |
| --- | --- | --- | --- |
| [**TrayCheck**](https://github.com/GustavoPaes20/TrayCheck) | Conferência de kits cirúrgicos, estoque e divergências (projeto acadêmico em equipe) | Modelei o banco MySQL: 5 migrações versionadas, gatilhos que garantem as regras de negócio, dados de demonstração e 70 verificações automatizadas; DER gerado por script; ERS, matriz de rastreabilidade e controle de itens de configuração | MySQL · SQL · Shell · Python |
| [**Avisa Manaus**](https://github.com/ArthurRN/ProjetoAvisaManausSite) | Denúncias georreferenciadas de problemas urbanos (Web + [Mobile](https://github.com/ArthurRN/AvisaManaus-Mobile)) | Um dos idealizadores; fiz o protótipo e a versão Web e programei junto com a equipe o app mobile | Node.js · Express · MongoDB · Google Maps API · React Native |
| [**Lab de Testes: Taxa de Entrega**](https://github.com/ArthurRN/Lab-teste-entrega-1408) | Teste de caixa-preta de uma regra de cálculo de frete | 13 casos de teste (partição por equivalência + valor-limite) seguindo a ISO/IEC/IEEE 29119-4, automatizados com Jest e relatório HTML | JavaScript · Jest |
| [**CorBot**](https://github.com/Cesar-Queiroz/inovatech25-) | Plataforma web educativa para crianças daltônicas | Interface e desafios interativos com foco em acessibilidade | HTML · CSS · JavaScript · Node.js |

<!--
  ECOLIZE: preencha "Minha parte" e cole a linha dentro da tabela acima.
| [**Ecolize**](https://github.com/GustavoPaes20/ecolize) | App de monitoramento de energia e água com sensores ESP32 | <SUA PARTE AQUI> | Expo · React Native · Node.js · MySQL |
-->

<!-- ===================== STACK ===================== -->
## 🛠️ Stack

<p align="center">
  <img alt="Linguagens" src="https://skillicons.dev/icons?i=ts,js,py,java,html,css&theme=dark">
  <br>
  <img alt="Backend e dados" src="https://skillicons.dev/icons?i=nodejs,express,postgres,mysql,mongodb&theme=dark">
  <br>
  <img alt="Mobile, infra e ferramentas" src="https://skillicons.dev/icons?i=react,docker,linux,git,github,figma&theme=dark">
</p>

<p align="center">
  <b>Também uso:</b> Expo · Hono · Drizzle ORM · Zod · Jest · GitHub Actions · Caddy · Trello (Kanban)<br>
  <b>Estudando agora:</b> Python e FastAPI · AWS (Cloud Practitioner) · Postman
</p>

<!-- ===================== ESTATÍSTICAS ===================== -->
## 📊 Estatísticas do GitHub

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg">
    <img height="165" alt="Estatísticas do GitHub" src="./profile/stats-light.svg">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/top-langs-dark.svg">
    <img height="165" alt="Linguagens mais usadas" src="./profile/top-langs-light.svg">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=ArthurRN&hide_border=true&locale=pt_BR&theme=github-dark-blue&ring=EA580C&fire=F97316&currStreakLabel=F97316">
    <img alt="Sequência de contribuições" src="https://streak-stats.demolab.com?user=ArthurRN&hide_border=true&locale=pt_BR&theme=default&ring=EA580C&fire=EA580C&currStreakLabel=EA580C">
  </picture>
</p>

<!-- ===================== COBRINHA (gerada pelo GitHub Actions) ===================== -->
## 🐍 Contribuições em movimento

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ArthurRN/ArthurRN/output/github-contribution-grid-snake-dark.svg">
  <img alt="Cobrinha percorrendo o gráfico de contribuições" src="https://raw.githubusercontent.com/ArthurRN/ArthurRN/output/github-contribution-grid-snake.svg">
</picture>

# Redação do Projeto — Desafio Final: Apresentação Profissional

**Aluna:** Mayara Barboza Silva  
**Programa:** Programa Trilhas (FAPEMA / SECTI)  
**Trilha:** Desenvolvimento Front-end  
**Perfil do GitHub:** [https://github.com/mayarabarbosasilva1999-sudo](https://github.com/mayarabarbosasilva1999-sudo)  
**Portfólio Publicado:** [https://mayarabarbosasilva1999-sudo.github.io/portifolio-mayara/](https://mayarabarbosasilva1999-sudo.github.io/portifolio-mayara/)  

---

## 1. Introdução e Resolução do Desafio

O **Desafio Final: Apresentação Profissional** teve como objetivo evoluir o primeiro portfólio construído no início da jornada do Programa Trilhas para uma plataforma madura de posicionamento profissional, capaz de comunicar de forma clara e estruturada minhas competências técnicas, minha trajetória multidisciplinar — unindo o Bacharelado em Enfermagem (UEMA), a formação em UX/UI Design e o Desenvolvimento Front-end — e os projetos desenvolvidos ao longo do curso para recrutadores e processos seletivos.

Para resolver o desafio de maneira abrangente, o trabalho foi dividido em três frentes complementares:
1. **Evolução Funcional e Visual do Portfólio Web:** Refatoração da aplicação original preservando a identidade visual do Design System proposto no Figma, adicionando o **Desafio 2 (Formulário de Inscrição & Tela de Login com Validação em JavaScript)**, a suíte de **16 Jogos Educativos Interativos**, o registro das atividades práticas dos módulos (*Casa em Chamas*, *Exercício Flexbox — Organizando Cubos*, *MakeItHappen*, *MyGamesDiary* e *Calculadora com Tema Claro/Escuro*) e uma nova página dedicada à **Jornada Formativa (`trilha.html`)**.
2. **Padronização de Documentação no GitHub:** Construção do **README de Perfil** (`mayarabarbosasilva1999-sudo/README.md`) funcionando como cartão de visitas executivo na página principal da conta, além da atualização completa dos arquivos `README.md` e licenciamento `MIT` nos repositórios dos projetos, seguindo padrões profissionais da comunidade open source (badges de status/tecnologias, arquitetura, instruções de instalação e uso, fluxo de contribuição e contatos).
3. **Deploy e Disponibilização Contínua em Produção:** Publicação e atualização da aplicação em nuvem utilizando o **GitHub Pages**, tornando o portfólio acessível publicamente por URL amigável em qualquer dispositivo conectado à internet.

---

## 2. Decisões Arquiteturais Tomadas

A arquitetura da solução foi guiada pelos princípios de **separação de responsabilidades**, **escalabilidade modular**, **acessibilidade** e **alta performance**.

### 2.1. Arquitetura Multi-Page Semântica
Em vez de concentrar todo o volume de informações em uma única página extensa, optou-se por uma estrutura multi-page intuitiva com navegação persistente no topo de todas as telas internas:
- **`index.html` (Home / Cartão de Visitas):** Apresentação imediata com fotografia de perfil otimizada, indicador de disponibilidade (*Open to Work*), resumo das tecnologias dominadas (`HTML5`, `CSS3`, `JavaScript`, `TypeScript`, `React`, `UX/UI`) e rotas diretas para as seções principais.
- **`sobre.html` (Perfil & Stack Categorizada):** Narrativa profissional conectando saúde, UX/UI e engenharia Front-end, acompanhada de habilidades agrupadas por domínio técnico e canais diretos de contato.
- **`projetos.html` (Vitrine Técnica em Três Camadas):** Estruturada estrategicamente em três níveis para facilitar a leitura técnica por recrutadores: *(i)* Desafios Oficiais do Programa Trilhas com links para código e deploy (incluindo o Desafio 2 de validação de formulários em dupla); *(ii)* Suíte interativa com 16 Jogos Educativos divididos em 4 áreas; e *(iii)* Projetos Guiados e Exercícios Práticos realizados durante os módulos de HTML, CSS/Flexbox, DOM, TypeScript, React e integração com APIs REST.
- **`trilha.html` (Mapeamento da Jornada Formativa):** Linha do tempo documentando mais de 100 aulas e práticas concluídas, desde lógica de programação e Git até TypeScript, Hooks, validação com React Hook Form + Zod, persistência com `localStorage` e protocolo HTTP.
- **`certificados.html` (Central de Comprovações):** Interface dedicada com componente visual em SVG conectada diretamente ao diretório público de certificados no Google Drive.

### 2.2. Design System com CSS Custom Properties e Layout Responsivo
- **Tokenização Visual (`:root`):** Refatoração da folha de estilos central (`style.css`) com variáveis CSS para cores de superfície, bordas, tipografia, acentos cromáticos e sombras. Isso garantiu consistência visual absoluta com o degradê *mesh* original do Figma e facilitou a manutenção dos novos componentes.
- **Abordagem Responsiva (Flexbox + CSS Grid):** Uso combinado de CSS Grid bidimensional para as galerias de cartões e Flexbox para alinhamento interno de cabeçalhos, badges e barras de navegação, com *Media Queries* (`max-width: 620px`) que adaptam as grades para coluna única em smartphones sem perda de legibilidade.
- **SEO e Acessibilidade:** Inclusão de meta tags de descrição (`meta name="description"`), hierarquia rigorosa de títulos (`h1` a `h3`), atributos `aria-label` em regiões de navegação, textos alternativos em imagens e `rel="noopener noreferrer"` em links externos.

### 2.3. Performance Zero-Dependency e Áudio Sintetizado
Optou-se por manter o núcleo do portfólio e dos 16 jogos educativos em **Vanilla Web (HTML5, CSS3 e JavaScript ES6+ puro)**, eliminando etapas complexas de build para hospedagem estática e assegurando carregamento instantâneo. Nos jogos interativos, os feedbacks sonoros de acerto e erro são gerados em tempo real via **Web Audio API**, dispensando o tráfego de arquivos de mídia pesados.

### 2.4. Arquitetura de Deploy e Infraestrutura Web
Aplicando os conceitos estudados no módulo de *Publicação e Otimização*, o projeto saiu do ambiente local (`localhost`) para produção por meio do **GitHub Pages**. Todo commit enviado à branch `main` dispara automaticamente o pipeline de publicação estática, servindo a aplicação sob protocolo seguro (`HTTPS`) com resolução global de DNS e alta disponibilidade 24/7.

---

## 3. Ferramentas e Tecnologias Utilizadas

| Categoria | Ferramentas / Tecnologias | Papel no Desafio Final |
| :--- | :--- | :--- |
| **Estruturação & SEO** | **HTML5 Semântico** | Marcação acessível das páginas, metadados de SEO e estruturação de conteúdo. |
| **Estilização & UI** | **CSS3 (Variáveis, Flexbox, Grid)** | Implementação do Design System baseado no Figma e adaptação responsiva mobile/desktop. |
| **Lógica & Interatividade** | **JavaScript (ES6+) & Web Audio API** | Manipulação do DOM, validação de formulários (Desafio 2), lógica e áudio dos jogos educativos. |
| **Repertório Formativo** | **TypeScript, React, Tailwind, Vite, Zod** | Tecnologias consolidadas nos módulos avançados e documentadas na vitrine técnica do portfólio. |
| **Documentação Técnica** | **Markdown & Shields.io** | Escrita padronizada do README de Perfil do GitHub e dos READMEs dos repositórios com badges visuais. |
| **Controle de Versão** | **Git & GitHub** | Versionamento semântico do código-fonte, colaboração em equipe e gestão de repositórios públicos. |
| **Hospedagem / Deploy** | **GitHub Pages** | Infraestrutura gratuita em nuvem para disponibilização pública do portfólio na internet. |
| **Ambiente & Design** | **VS Code, Figma & Google Drive** | Desenvolvimento local, referência visual de UI/UX e armazenamento em nuvem das certificações. |

---

## 4. Conclusão

A conclusão deste Desafio Final transformou o projeto inicial em um ecossistema completo de apresentação profissional. A combinação de um portfólio publicado em produção, repositórios devidamente documentados e um perfil de GitHub estruturado demonstra não apenas o domínio técnico das ferramentas de Front-end estudadas ao longo do Programa Trilhas, mas também maturidade na organização de software, atenção à experiência do usuário e prontidão para colaborar em equipes reais do mercado de tecnologia.

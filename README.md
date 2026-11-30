# Pedro Lucas Francisco — Portfólio

**Portfólio pessoal interativo, navegado como uma rede neural: o fundo é um céu de nós em movimento e cada seção é parte dessa rede.**

![Status: publicado](https://img.shields.io/badge/status-publicado-0F766E)
![HTML, CSS e JavaScript](https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20JavaScript-sem%20build-0F766E)
![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-0F766E)

## Demonstração

**Site:** <https://plfrancisco.github.io/portfolio/>

## O que entrega

- **Síntegra Twin:** gêmeo digital de previsão de demanda que se narra sozinho. Três agentes (Scout, Keeper e Director) processam eventos e a previsão reage a cenários injetados.
- **Projetos:** visão computacional aplicada (TrapSight), com links para demonstração, imagens de teste e código.
- **Rede de competências:** grafo interativo das tecnologias que uso. Passar o mouse acende as conexões e clicar filtra os projetos relacionados.
- **Trajetória:** experiência e formação, alternadas por abas.
- **Contato:** links e cópia rápida do e-mail.
- **PT/EN:** troca de idioma sem recarregar a página.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Interface | HTML, CSS e JavaScript puros (ES modules), sem framework |
| Animações | Canvas e SVG, com respeito a `prefers-reduced-motion` |
| Publicação | GitHub Pages, a partir da branch `main` |

## Executar localmente

Não há etapa de build; qualquer servidor estático serve. Por exemplo, com Python:

```bash
git clone https://github.com/plfrancisco/portfolio.git
cd portfolio
python -m http.server 8000
```

Depois abra <http://localhost:8000>.

## Estrutura

```
index.html
css/      estilos por seção
js/       módulos (rede, Síntegra Twin, competências, i18n, ...)
data/     conteúdo e dicionários PT/EN
public/   imagens e logos das tecnologias
```

O conteúdo dos projetos fica em [`data/content.js`](data/content.js) e os textos por idioma em [`data/i18n-pt.js`](data/i18n-pt.js) e [`data/i18n-en.js`](data/i18n-en.js).

## Créditos

Logos das tecnologias do [Simple Icons](https://simpleicons.org/); as marcas pertencem aos respectivos donos.

As telas em `public/projects/` são do aplicativo em um iPhone 11 simulado, com dados fictícios. As fotos de armadilha que aparecem nelas vêm do [TrapSight](https://github.com/plfrancisco/trapsight-pi3#créditos-e-dados), que traz os créditos dos conjuntos de dados usados (iNaturalist e conjuntos sob CC BY 4.0).

## Autor

**Pedro Lucas Francisco**, Tecnologia em Sistemas Inteligentes, Fatec Pompeia.

[Portfólio](https://plfrancisco.github.io/portfolio/) · [GitHub](https://github.com/plfrancisco) · [LinkedIn](https://www.linkedin.com/in/pedro-lucas-francisco)

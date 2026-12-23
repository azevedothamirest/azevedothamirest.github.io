<div align="center">

<img src="assets/logo.svg" alt="" width="72">

# Thamires Azevedo · Portfólio

**QA, criadora do [@qa.thami](https://www.instagram.com/qa.thami/) e palestrante.<br>Conteúdo, palestras e ferramentas para quem quer aprender qualidade de software na prática.**

[![Abrir o site](https://img.shields.io/badge/Abrir%20o%20site-azevedothamirest.github.io-1FD65F?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0A0A0A)](https://azevedothamirest.github.io)

![HTML5](https://img.shields.io/badge/HTML5-0A0A0A?style=flat-square&logo=html5&logoColor=1FD65F)
![CSS3](https://img.shields.io/badge/CSS3-0A0A0A?style=flat-square&logo=css3&logoColor=A78BFA)
![JavaScript](https://img.shields.io/badge/JavaScript-0A0A0A?style=flat-square&logo=javascript&logoColor=FF1F8E)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-0A0A0A?style=flat-square&logo=githubpages&logoColor=EDEDED)

</div>

---

## ✨ O que tem no site

| | Seção | Conteúdo |
|---|---|---|
| 🧭 | **Trajetória** | Experiência profissional e formação em QA |
| 🎤 | **Ensino e palestras** | @qa.thami, e-book *Comece por aqui, QA!*, TDC e GDG DevFest |
| 🛠️ | **Ferramentas** | Projetos de código aberto, como o [QA Scout](https://github.com/azevedothamirest/qa-scout) |
| 💬 | **Contato** | Palestras, parcerias de conteúdo e eventos |

## 🧱 Como é feito

Página **estática e sem build**: um único `index.html` com CSS e JavaScript, publicada direto pelo GitHub Pages a cada push na `main`.

```text
azevedothamirest.github.io/
├── index.html        ← o site inteiro
├── serve.js          ← servidor local para desenvolvimento
└── assets/           ← logo, ícones, letras e fotos das palestras
```

O visual segue o **design system do @qa.thami**: Space Grotesk e IBM Plex, seções que alternam entre escuro e claro, uma cor de destaque por seção (verde `#1FD65F`, lilás `#A78BFA` ou rosa `#FF1F8E`) e marca-texto na frase-chave. Cores e letras ficam em variáveis no começo do CSS; cada seção escolhe o tema com `data-theme` e a cor com `data-cor`.

## 💻 Rodar localmente

```bash
node serve.js
```

E abra <http://localhost:5050>.

## 📬 Contato

[LinkedIn](https://www.linkedin.com/in/qathamiresazevedo) · [Instagram](https://www.instagram.com/qa.thami/) · [E-mail](mailto:azevedothamirest@gmail.com)

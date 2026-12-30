<div align="center">

<img src="assets/app-icon.png" alt="Ícone Monogatari" width="112" />

# Monogatari · 物語

**Um lar para suas histórias.**

*“Um espaço onde histórias ganham vida.”*

![Versão](https://img.shields.io/badge/versão-0.1.15-B59A79?style=flat-square&labelColor=17191F)
![Windows](https://img.shields.io/badge/Windows-.exe_(NSIS)-8296A9?style=flat-square&labelColor=17191F)
![Android](https://img.shields.io/badge/Android-.apk-8296A9?style=flat-square&labelColor=17191F)
![Offline](https://img.shields.io/badge/Offline--first-100%25-B59A79?style=flat-square&labelColor=17191F)

</div>

---

## Sobre

**Monogatari** *(物語 — história, narrativa ou conto)* é um aplicativo de escrita literária minimalista, inspirado na estética editorial japonesa. Criado para oferecer um ambiente silencioso, acolhedor e livre de distrações — tanto no **Desktop** quanto no **Mobile** — sem depender de internet ou nuvem para funcionar.

---

## Downloads

A versão oficial mais recente está disponível na aba **[Releases](https://github.com/ZeniteSoftware/monogatari-releases/releases/latest)**:

| Plataforma | Arquivo | Observações |
| :--- | :--- | :--- |
| **Windows (x64)** | `Monogatari-Setup.exe` | Instalador NSIS em PT-BR (`currentUser`), com atualização automática |
| **Android** | `Monogatari-Android.apk` | APK assinado offline-first, barra inferior acima do teclado e atualização automática |

### Verificação de Segurança (`v0.1.15`)

Todos os instaladores oficiais podem ser conferidos pelo **SHA-256**, **VirusTotal** e **Sophos Intelix**:

| Plataforma | SHA-256 | Relatórios |
| :--- | :--- | :--- |
| **Android (`.apk`)** | `07fb0d2dc7b221980e770f705f4657427326f816bf8800043df1ae4870f321b5` | [VirusTotal](https://www.virustotal.com/gui/file/07fb0d2dc7b221980e770f705f4657427326f816bf8800043df1ae4870f321b5/detection) |
| **Windows (`.exe`)** | `e78e7c9e4cd144325cbfd671793dbc506dd9c6a6321baf69488bf250efac7109` | [VirusTotal (61/62 limpos)](https://www.virustotal.com/gui/file/e78e7c9e4cd144325cbfd671793dbc506dd9c6a6321baf69488bf250efac7109/detection) · [Intelix Dinâmico](https://intelix.sophos.com/report/d2d63990af3a46e5aa72afb746cf201d/dynamic/file) · [Estático](https://intelix.sophos.com/report/d2d63990af3a46e5aa72afb746cf201d/static/file) |

> **Nota de transparência (Windows):** após migrar para HTTP nativo em Rust na **0.1.15**, o **Microsoft Defender passou a aprovar o arquivo (limpo)**. Por ser um instalador Tauri/NSIS ainda **sem assinatura digital (Code Signing)**, apenas um alerta genérico de *Machine Learning* pode aparecer (**1/62 — Sophos: Generic ML PUA**).
>
> **Nota de transparência (Android):** por usar atualização automática fora da Google Play (`REQUEST_INSTALL_PACKAGES`) com assinatura própria, o Play Protect pode exibir aviso preventivo até a conclusão da análise enviada ao Google.

---

## Visual do App

### Desktop

<div align="center">
  <img src="assets/desktop-dark.png" alt="Monogatari Desktop — Tema Escuro (Ink)" width="92%" />
</div>

### Mobile

<table>
  <tr>
    <td align="center"><img src="assets/mobile-home.png" alt="Tela inicial Mobile" width="240" /></td>
    <td align="center"><img src="assets/mobile-library.png" alt="Calendário e Biblioteca Mobile" width="240" /></td>
    <td align="center"><img src="assets/mobile-settings.png" alt="Configurações Mobile v0.1.14" width="240" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Tela inicial e marca d’água</sub></td>
    <td align="center"><sub>Calendário, metas e estante</sub></td>
    <td align="center"><sub>Configurações, créditos e apoio</sub></td>
  </tr>
</table>
</div>

---

## Principais Funcionalidades

- **Estante de Livros & Capas de Manuscrito** — envie uma imagem de capa personalizada ou deixe o app gerar automaticamente uma capa provisória de manuscrito com título, subtítulo, estado, ornamento `物語` e autor(a).
- **Criação Instantânea (estilo Obsidian)** — clique em `+ Nova história` e comece a escrever imediatamente, sem formulários no caminho.
- **Editor Rico sem Distrações** — baseado em TipTap, com formatação completa em **balão flutuante** no Desktop e **barra fixa inferior** no Mobile (com `Desfazer`/`Refazer`, travessão `—`, aspas tipográficas `“ ”` e atalhos Markdown).
- **Comentários Inline & Vínculo com Anotações** — marque qualquer trecho ou linha com indicadores na margem direita e traço diagonal abaixo do texto.
- **Organização Editorial** — gerencie **Capítulos** (com reordenação e navegação rápida), **Personagens** (fichas livres) e **Anotações**.
- **Calendário de Escrita & Streaks** — acompanhe sequência atual, recorde, meta diária configurável, mapa de calor de 12 semanas, agenda de prazos (início e entrega), registro manual de palavras e lembrete do dia.
- **Modo Foco & Modo Leitura** — interface quase invisível com *Wake Lock* no Modo Foco e leitura sem abrir o teclado no celular.
- **Buscar e Substituir** — busca instantânea dentro do capítulo ativo.
- **Gestos Nativos & Atualização Automática** — arraste pela borda esquerda para abrir a sidebar, botão Voltar inteligente no Android, backup local em JSON/Markdown, atualização automática e tela **“O que mudou”** após cada nova versão.

---

## Identidade Visual

| Token | Cor | Uso |
| :--- | :--- | :--- |
| **Ink** | `#17191F` | Fundo principal (tema escuro) |
| **Slate** | `#292D36` | Superfícies e cartões |
| **Paper** | `#E9E3D8` | Textos principais e alternativa clara |
| **Tan** | `#B59A79` | Destaques, ornamentos e metas |
| **Mist** | `#8296A9` | Elementos secundários e comentários |

**Tipografia** (100% empacotada offline):
- **Títulos:** *Cormorant Garamond*
- **Corpo / Leitura:** *Noto Serif*
- **Interface:** *Inter*
- **Japonês (`物語`):** *Noto Serif JP*

---

<div align="center">

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mark-light.png" />
    <img src="assets/mark-dark.png" alt="Monogatari" height="48" />
  </picture>
  &nbsp;&nbsp;&nbsp;<img src="assets/divider.svg" alt="" height="36" />&nbsp;&nbsp;&nbsp;
  <img src="assets/zenite-icon.png" alt="Zênite Software" height="44" />
</p>

**Desenvolvido por:** cafx  
**Publicado por:** Zênite Software

[☕ Apoiar o desenvolvedor (cafx)](https://buymeacoffee.com/cafx)

</div>


# ❄️ Frieren Winter

> Where programming meets digital art.

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk)
![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue?style=flat-square)
![Java 2D](https://img.shields.io/badge/Rendering-Java%202D-purple?style=flat-square)
![FFmpeg](https://img.shields.io/badge/FFmpeg-Optional-007808?style=flat-square&logo=ffmpeg)
![Creative Coding](https://img.shields.io/badge/Creative-Coding-blueviolet?style=flat-square)

**Languages:** [English](#english) | [Português](#português)

---

![Frieren Winter Animation](./preview.gif)

---

## English

### About the project

**Frieren Winter** is an experimental creative coding project inspired by the anime *Frieren: Beyond Journey's End*.

The animation portrays Frieren, Fern, and Stark contemplating a peaceful winter landscape beneath a snow-covered tree, overlooking a distant illuminated kingdom.

The project explores the intersection of software development and digital art through three different rendering techniques: colored ASCII art, pointillism, and sand-grain rendering.

### Features

- Colored ASCII art rendering.
- Pointillism-based visualization.
- Sand-grain rendering.
- Smooth transitions between visual styles.
- Continuous winter animation.
- Frame interpolation.
- Keyboard-controlled rendering modes.
- Resizable graphical interface.
- Embedded animation assets.
- GIF and MP4 export through the command line.
- Customizable export resolution, duration, and frame rate.
- Offline frame rendering without opening the graphical interface.

### Rendering techniques

| Mode | Description |
|---|---|
| ASCII Art | Reconstructs the scene using colored characters based on pixel luminosity. |
| Pointillism | Represents the landscape through small colored dots. |
| Sand Grains | Recreates the image using fine granular particles. |
| Automatic | Gradually transitions between all three rendering techniques. |

### Technologies

- Java 21
- Java Swing
- Java 2D
- AWT
- BufferedImage
- ImageIO
- Base64
- FFmpeg (optional)

### Requirements

- Java Development Kit (JDK 21 recommended).
- FFmpeg, required only for MP4 export.

The graphical application and GIF export do not require external libraries, Maven, or Gradle.

### Getting started

Clone the repository or download the `FrierenWinter.java` file.

Compile the application:

```bash
javac FrierenWinter.java
```

Run the animation:

```bash
java FrierenWinter
```

### Keyboard controls

| Key | Action |
|---|---|
| 1 | ASCII rendering |
| 2 | Pointillism rendering |
| 3 | Sand-grain rendering |
| A | Automatic transitions |
| Space | Pause / Resume |
| R | Restart animation |

### Exporting animations

The application supports offline rendering, allowing animations to be exported directly from the command line without screen recording.

#### GIF export

```bash
java FrierenWinter --export-gif
```

Default output: `preview.gif`

No external dependencies are required.

#### MP4 export

Install FFmpeg and make sure it is available in your system PATH.

On Windows:

```powershell
winget install Gyan.FFmpeg
```

Verify the installation:

```bash
ffmpeg -version
```

Export the animation:

```bash
java FrierenWinter --export-mp4
```

Default output: `FrierenWinter.mp4`

### Command-line arguments

| Argument | Description | Default |
|---|---|---|
| `--export-gif` | Export as GIF | — |
| `--export-mp4` | Export as MP4 | — |
| `--fps` | Frames per second | 25 GIF / 30 MP4 |
| `--duration` | Duration in seconds | 18 |
| `--width` | Output width | 960 |
| `--height` | Output height | 712 |
| `--output` | Output filename | Format-dependent |
| `--test` | Run rendering tests | — |

### Export examples

Generate a lightweight GIF for GitHub:

```bash
java FrierenWinter --export-gif --fps 20 --duration 18 --width 720 --height 534 --output preview.gif
```

Generate a 60 FPS MP4 video:

```bash
java FrierenWinter --export-mp4 --fps 60 --duration 18 --output FrierenWinter.mp4
```

### Project objectives

This project was developed to explore:

- Creative coding.
- Computer graphics.
- Digital image processing.
- Real-time graphical rendering.
- Frame-based animation.
- Visual interpolation.
- Rendering performance optimization.
- Offline animation rendering.
- Alternative digital art techniques.

Frieren Winter explores Java not only as a programming language for conventional software development, but also as a medium for artistic expression.

---

## Português

### Sobre o projeto

**Frieren Winter** é um projeto experimental de programação criativa inspirado no anime *Frieren e a Jornada para o Além*.

A animação retrata Frieren, Fern e Stark contemplando uma tranquila paisagem de inverno sob uma árvore coberta de neve, diante de um reino iluminado ao longe.

O projeto explora a interseção entre desenvolvimento de software e arte digital por meio de três técnicas distintas de renderização: ASCII colorido, pontilhismo e grãos de areia.

### Funcionalidades

- Renderização em ASCII colorido.
- Visualização em pontilhismo.
- Renderização em grãos de areia.
- Transições suaves entre estilos visuais.
- Animação contínua de inverno.
- Interpolação entre quadros.
- Controle dos estilos pelo teclado.
- Interface gráfica redimensionável.
- Recursos de animação incorporados ao código.
- Exportação em GIF e MP4 pelo terminal.
- Resolução, duração e FPS personalizáveis.
- Renderização offline sem abertura da interface gráfica.

### Técnicas de renderização

| Modo | Descrição |
|---|---|
| ASCII Art | Reconstrói o cenário utilizando caracteres coloridos com base na luminosidade dos pixels. |
| Pontilhismo | Representa a paisagem por meio de pequenos pontos coloridos. |
| Grãos de areia | Recria a imagem utilizando partículas granulares. |
| Automático | Realiza transições graduais entre as três técnicas de renderização. |

### Tecnologias utilizadas

- Java 21
- Java Swing
- Java 2D
- AWT
- BufferedImage
- ImageIO
- Base64
- FFmpeg (opcional)

### Requisitos

- Java Development Kit (JDK 21 recomendado).
- FFmpeg, necessário exclusivamente para exportação em MP4.

A interface gráfica e a exportação em GIF não necessitam de bibliotecas externas, Maven ou Gradle.

### Como executar

Clone o repositório ou baixe o arquivo `FrierenWinter.java`.

Compile a aplicação:

```bash
javac FrierenWinter.java
```

Execute a animação:

```bash
java FrierenWinter
```

### Controles

| Tecla | Ação |
|---|---|
| 1 | Renderização ASCII |
| 2 | Renderização em pontilhismo |
| 3 | Renderização em grãos de areia |
| A | Transições automáticas |
| Espaço | Pausar / Continuar |
| R | Reiniciar animação |

### Exportação de animações

A aplicação permite renderizar e exportar animações diretamente pelo terminal, sem a necessidade de gravar a tela ou abrir a interface gráfica.

#### Exportação em GIF

```bash
java FrierenWinter --export-gif
```

Arquivo gerado por padrão: `preview.gif`

Não requer dependências externas.

#### Exportação em MP4

Instale o FFmpeg e certifique-se de que ele esteja disponível na variável de ambiente PATH.

No Windows:

```powershell
winget install Gyan.FFmpeg
```

Verifique a instalação:

```bash
ffmpeg -version
```

Exporte a animação:

```bash
java FrierenWinter --export-mp4
```

Arquivo gerado por padrão: `FrierenWinter.mp4`

### Parâmetros do terminal

| Parâmetro | Descrição | Padrão |
|---|---|---|
| `--export-gif` | Exportar em GIF | — |
| `--export-mp4` | Exportar em MP4 | — |
| `--fps` | Quadros por segundo | 25 GIF / 30 MP4 |
| `--duration` | Duração em segundos | 18 |
| `--width` | Largura da exportação | 960 |
| `--height` | Altura da exportação | 712 |
| `--output` | Nome do arquivo | Conforme o formato |
| `--test` | Executar testes de renderização | — |

### Exemplos de exportação

Gerar um GIF otimizado para o GitHub:

```bash
java FrierenWinter --export-gif --fps 20 --duration 18 --width 720 --height 534 --output preview.gif
```

Gerar um vídeo MP4 com 60 FPS:

```bash
java FrierenWinter --export-mp4 --fps 60 --duration 18 --output FrierenWinter.mp4
```

### Objetivos do projeto

O projeto foi desenvolvido com o propósito de explorar:

- Programação criativa.
- Computação gráfica.
- Processamento digital de imagens.
- Renderização gráfica em tempo real.
- Animação baseada em quadros.
- Interpolação visual.
- Otimização de desempenho gráfico.
- Renderização offline de animações.
- Técnicas alternativas de arte digital.

Frieren Winter explora o Java não apenas como uma linguagem de programação para desenvolvimento convencional de software, mas também como um meio de expressão artística.

---

## Project structure / Estrutura do projeto

```text
FrierenWinter/
├── FrierenWinter.java
├── preview.gif
├── README.md
└── .gitignore
```

---

## Disclaimer / Aviso

This is an unofficial, non-commercial fan project created for educational and artistic purposes. The animation assets were created with AI assistance. All rights to the original characters and franchise belong to their respective copyright holders.

Este é um projeto de fã não oficial e não comercial, desenvolvido para fins educacionais e artísticos. Os recursos visuais da animação foram criados com auxílio de inteligência artificial. Todos os direitos sobre os personagens e a franquia original pertencem aos seus respectivos detentores.

---

*Even the longest winter eventually becomes a memory.*
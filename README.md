# Hello World Futurista

Uma página **Hello World** com design cyberpunk/futurista, criada inteiramente com [Claude](https://claude.ai).

## Preview

Interface estilo HUD com visual de terminal hacker: fundo escuro, neon cyan/magenta/verde, efeitos de glitch e animações interativas.

## Funcionalidades

- **Matrix Rain** — chuva de caracteres katakana e hexadecimais animada em canvas
- **Sistema de partículas** — partículas ambiente flutuando + explosões ao clicar
- **Título com glitch** — efeito glitch CSS com camadas magenta e verde
- **Typewriter** — subtítulo com animação de digitação rotativa
- **Métricas em tempo real** — uptime, contagem de cliques, FPS e quantidade de partículas
- **Barras de progresso** — valores aleatorizados periodicamente
- **Terminal interativo** — comandos disponíveis: `help`, `hello`, `time`, `whoami`, `scan`, `hack`, `matrix`, `burst`, `clear`
- **Ripple ao clicar** — efeito de onda ciano em cada clique
- **Relógio** — hora local em tempo real na barra de status

## Como usar

Abra o arquivo [index.html](index.html) diretamente no navegador — não requer servidor nem dependências externas.

```bash
# Opção simples: abrir o arquivo
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

## Comandos do terminal

| Comando  | Descrição                        |
|----------|----------------------------------|
| `help`   | Lista todos os comandos          |
| `hello`  | Saudação do sistema              |
| `time`   | Hora e data atual                |
| `whoami` | Identidade do operador           |
| `scan`   | Simula escaneamento de portas    |
| `matrix` | Liga/desliga a Matrix Rain       |
| `burst`  | Dispara explosão de partículas   |
| `hack`   | Sequência de "hacking" animada   |
| `clear`  | Limpa a saída do terminal        |

## Tecnologias

- HTML5 / CSS3 / JavaScript vanilla
- Canvas API (Matrix Rain + partículas)
- CSS animations (`@keyframes`, `clip-path`, `text-shadow`)
- Sem frameworks, sem dependências

## Origem

Criado inteiramente com [claude.ai](https://claude.ai) como demonstração de design futurista gerado por IA.

# JS-DOS Turtle System v2.2

![Screenshot](assets/screenshot.png)

A retro-styled, web-based Turtle Graphics implementation with a DOS command-line interface. This project brings the classic Logo programming experience to the modern web, wrapped in a nostalgic CRT monitor aesthetic.

## Features

- **Retro DOS Interface**: Authentic command-line experience with CRT visual effects (scanlines, screen curvature, glow).
- **Turtle Graphics Engine**: Complete implementation of standard Logo commands (`FD`, `BK`, `RT`, `LT`, `REPEAT`, etc.).
- **Dual-Layer Rendering**: Optimized performance using separate canvases for the drawing paths and the turtle cursor.
- **Batch Mode**: Write and execute multi-line scripts directly in the browser.
- **Built-in Examples**: Includes pre-loaded scripts like `FLOWER`, `SNOW`, `BURST`, and `MANDALA`.
- **Command History**: Use Up/Down arrows to navigate through your command history.

## Quick Start

This is a static web application with no build process required for basic usage.

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd turtle-geometry
   ```

2. **Run the application**
   Simply open `index.html` in your favorite modern web browser.

   _Optional_: You can use a simple HTTP server if you prefer:

   ```bash
   npx http-server .
   ```

## Usage Guide

### Basic Commands

| Command    | Alias | Description          | Example                     |
| ---------- | ----- | -------------------- | --------------------------- |
| `FORWARD`  | `FD`  | Move forward         | `FD 100`                    |
| `BACK`     | `BK`  | Move backward        | `BK 50`                     |
| `RIGHT`    | `RT`  | Turn right (degrees) | `RT 90`                     |
| `LEFT`     | `LT`  | Turn left (degrees)  | `LT 45`                     |
| `REPEAT`   | -     | Loop commands        | `REPEAT 4 [ FD 100 RT 90 ]` |
| `HOME`     | -     | Return to center     | `HOME`                      |
| `CLS`      | `CS`  | Clear screen         | `CLS`                       |
| `SETCOLOR` | -     | Set pen color        | `SETCOLOR #FF0000`          |

### System Commands

- **`HELP`**: Show available commands.
- **`DIR`**: List available built-in scripts.
- **`RUN <filename>`**: Execute a built-in script (e.g., `RUN FLOWER`).
- **`BATCH`**: Enter multi-line input mode.
- **`EXIT`**: Exit current mode (Batch or Turtle).

### Batch Mode

Type `BATCH` to enter a multi-line input mode where you can define complex patterns without them executing immediately.

1. Type `BATCH` and press Enter.
2. Enter your commands line by line.
3. Type `RUN` or `GO` to execute the buffer.
4. Type `EXIT` to cancel.

## Examples

Try running these commands to see what the system can do:

```bash
RUN FLOWER
RUN SNOW
RUN BURST
RUN MANDALA
```

## Tech Stack

- **HTML5 Canvas**: For high-performance 2D rendering.
- **Vanilla JavaScript**: No frameworks, lightweight and fast.
- **CSS3**: For the CRT monitor styling and animations.

## License

ISC

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of browser-based games, each as a single self-contained HTML file with no build step, no dependencies, and no server required. Open any `.html` file directly in a browser to play.

## Architecture

Each game is a single `.html` file with inline `<style>` and `<script>`. There is no shared code, no bundler, no package manager, and no framework — pure HTML/CSS/JS only.

**Current games:**
- `tictactoe.html` — 3×3 two-player Tic Tac Toe with scoreboard
- `gobblet.html` — 4×4 two-player Gobblet with nested piece stacks, gobbling mechanics, and win detection

## Conventions

- Dark theme (`#1a1a2e` background) with player colors red (`#e94560`) and blue (`#4fc3f7`)
- Pieces rendered as CSS radial-gradient circles sized proportionally (not SVG or canvas)
- Game state is plain JS objects/arrays mutated in place; a single `render()` function rebuilds the DOM from scratch on each state change
- No comments in code unless the logic is non-obvious

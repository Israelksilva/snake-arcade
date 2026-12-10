# 🐍 Snake Game - Clássico Reimaginado

Este é um projeto de um jogo da cobrinha (Snake) moderno e personalizável, focado em uma experiência visual limpa e jogabilidade fluida.

## 📸 Telas
| Início | Durante o jogo | Fim de jogo |
|:---:|:---:|:---:|
| <img width="260" alt="Tela inicial" src="https://github.com/user-attachments/assets/f54d5c05-b3d7-4220-b2d1-c0c0ef77fdb7" /> | <img width="260" alt="Durante o jogo" src="https://github.com/user-attachments/assets/dd68c1c7-5330-471e-8b2e-21f0332dfb00" /> | <img width="260" alt="Fim de jogo" src="https://github.com/user-attachments/assets/b5f7cbbf-911e-4939-b03b-40a2b39a72fd" /> |

## 🚀 Funcionalidades
- **Visual:** tabuleiro xadrez, brilho na comida e olhos que acompanham a direção.
- **Dificuldade progressiva:** a cobra acelera um pouco a cada fruta.
- **Pausa:** pela barra de espaço ou tecla P, e automática ao trocar de aba.
- **Celular:** tabuleiro responsivo, controle por deslize e botões na tela.
- **Recorde:** a maior pontuação fica salva no navegador (LocalStorage).
- **Skins:** troque a cabeça, o corpo e a comida por imagens suas.

## 🎨 Como personalizar (skins)
Coloque na pasta raiz do projeto os arquivos que quiser usar (imagens quadradas ficam melhores):

| Arquivo | Substitui |
|---|---|
| `cabeca.png` | cabeça da cobra |
| `corpo.png` | corpo da cobra |
| `comida.png` | fruta |

Sem o arquivo, o jogo usa o desenho padrão.

## 🕹️ Como Jogar
1. Abra o arquivo `index.html` em qualquer navegador.
2. Clique em **INICIAR JOGO**.
3. Use as **setas do teclado** ou as teclas **WASD** para controlar a direção (no celular, deslize no tabuleiro).
4. O objetivo é comer a fruta para crescer e bater recordes sem colidir com as paredes ou com o próprio corpo.

## 🛠️ Tecnologias Utilizadas
- **HTML5** (Canvas para renderização gráfica)
- **CSS3** (Layout responsivo e estilização de overlays)
- **JavaScript** (Lógica de colisão, persistência de dados e motor de jogo)

---
Desenvolvido com 🟢 por **Israel Alcantara**

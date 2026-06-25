{
  "name": "royal-chess-arena",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "chess.js": "^1.0.0-beta.6",
    "lucide-react": "^0.546.0",
    "react": "^19.0.1",
    "react-dom": "^19.0.1"
  },
  "devDependencies": {
    "@types/react": "^19.0.1",
    "@types/react-dom": "^19.0.1",
    "@vitejs/plugin-react": "^5.0.4",
    "tailwindcss": "^4.1.14",
    "typescript": "^5.8.2",
    "vite": "^6.2.3"
  }
}<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Royal Chess Arena - Play Chess Online against Minimax AI</title>
    <meta name="description" content="Experience Royal Chess Arena with a sophisticated dark aesthetic. Play against a responsive Minimax AI engine or locally in pass & play mode with precise match logging." />
    <meta name="keywords" content="chess, chess game, play chess, minimax ai, chess online, local pass and play, royal chess arena" />
    <meta name="author" content="Royal Chess Arena" />
  </head>
  <body class="bg-[#0a0a0a]">
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600&family=Fira+Code:wght@400;500&display=swap');
@import "tailwindcss";

@theme {
  --font-serif: "Cormorant Garamond", Georgia, serif;
  --font-sans: "Inter", system-ui, sans-serif;
  --font-mono: "Fira Code", monospace;
  
  --color-sophisticated-bg: #0a0a0a;
  --color-sophisticated-card: #151515;
  --color-sophisticated-accent: #e0dcd0;
  --color-sophisticated-border: #2a2a2a;
}

@layer utilities {
  .animate-fade-in {
    animation: fadeIn 0.4s ease-out forwards;
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
import { Chess } from "chess.js";

const PIECE_VALUES: Record<string, number> = {
  p: 100,
  n: 320,
  b: 330,
  r: 500,
  q: 900,
  k: 20000,
};

const PAWN_TABLE = [
  [0,  0,  0,  0,  0,  0,  0,  0],
  [50, 50, 50, 50, 50, 50, 50, 50],
  [10, 10, 20, 30, 30, 20, 10, 10],
  [5,  5, 10, 25, 25, 10,  5,  5],
  [0,  0,  0, 20, 20,  0,  0,  0],
  [5, -5,-10,  0,  0,-10, -5,  5],
  [5, 10, 10,-20,-20, 10, 10,  5],
  [0,  0,  0,  0,  0,  0,  0,  0]
];

const KNIGHT_TABLE = [
  [-50,-40,-30,-30,-30,-30,-40,-50],
  [-40,-20,  0,  0,  0,  0,-20,-40],
  [-30,  0, 10, 15, 15, 10,  0,-30],
  [-30,  5, 15, 20, 20, 15,  5,-30],
  [-30,  0, 15, 20, 20, 15,  0,-30],
  [-30,  5, 10, 15, 15, 10,  5,-30],
  [-40,-20,  0,  5,  5,  0,-20,-40],
  [-50,-40,-30,-30,-30,-30,-40,-50]
];

const BISHOP_TABLE = [
  [-20,-10,-10,-10,-10,-10,-10,-20],
  [-10,  0,  0,  0,  0,  0,  0,-10],
  [-10,  0,  5, 10, 10,  5,  0,-10],
  [-10,  5,  5, 10, 10,  5,  5,-10],
  [-10,  0, 10, 10, 10, 10,  0,-10],
  [-10, 10, 10, 10, 10, 10, 10,-10],
  [-10,  5,  0,  0,  0,  0,  5,-10],
  [-20,-10,-10,-10,-10,-10,-10,-20]
];

const ROOK_TABLE = [
  [0,  0,  0,  0,  0,  0,  0,  0],
  [5, 10, 10, 10, 10, 10, 10,  5],
  [-5,  0,  0,  0,  0,  0,  0, -5],
  [-5,  0,  0,  0,  0,  0,  0, -5],
  [-5,  0,  0,  0,  0,  0,  0, -5],
  [-5,  0,  0,  0,  0,  0,  0, -5],
  [-5,  0,  0,  0,  0,  0,  0, -5],
  [0,  0,  0,  5,  5,  0,  0,  0]
];

const QUEEN_TABLE = [
  [-20,-10,-10, -5, -5,-10,-10,-20],
  [-10,  0,  0,  0,  0,  0,  0,-10],
  [-10,  0,  5,  5,  5,  5,  0,-10],
  [-5,  0,  5,  5,  5,  5,  0, -5],
  [0,  0,  5,  5,  5,  5,  0, -5],
  [-10,  5,  5,  5,  5,  5,  0,-10],
  [-10,  0,  5,  0,  0,  0,  0,-10],
  [-20,-10,-10, -5, -5,-10,-10,-20]
];

const KING_MIDDLE_TABLE = [
  [-30,-40,-40,-50,-50,-40,-40,-30],
  [-30,-40,-40,-50,-50,-40,-40,-30],
  [-30,-40,-40,-50,-50,-40,-40,-30],
  [-30,-40,-40,-50,-50,-40,-40,-30],
  [-20,-30,-30,-40,-40,-30,-30,-20],
  [-10,-20,-20,-20,-20,-20,-20,-10],
  [20, 20,  0,  0,  0,  0, 20, 20],
  [20, 30, 10,  0,  0, 10, 30, 20]
];

export function evaluateBoard(game: Chess): number {
  let score = 0;
  const board = game.board();

  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      const piece = board[r][c];
      if (!piece) continue;

      const type = piece.type;
      const color = piece.color;
      let pieceValue = PIECE_VALUES[type] || 0;
      let tableValue = 0;

      let table: number[][] | null = null;
      switch (type) {
        case "p": table = PAWN_TABLE; break;
        case "n": table = KNIGHT_TABLE; break;
        case "b": table = BISHOP_TABLE; break;
        case "r": table = ROOK_TABLE; break;
        case "q": table = QUEEN_TABLE; break;
        case "k": table = KING_MIDDLE_TABLE; break;
      }

      if (table) {
        const row = color === "w" ? r : 7 - r;
        const col = color === "w" ? c : 7 - c;
        tableValue = table[row][col];
      }

      const totalValue = pieceValue + tableValue;
      if (color === "w") {
        score += totalValue;
      } else {
        score -= totalValue;
      }
    }
  }

  return score;
}

function minimax(
  game: Chess,
  depth: number,
  alpha: number,
  beta: number,
  isMaximizingPlayer: boolean
): { score: number; move: string | null } {
  if (depth === 0 || game.isGameOver()) {
    return { score: evaluateBoard(game), move: null };
  }

  const moves = game.moves({ verbose: true });
  moves.sort((a, b) => {
    const aScore = a.captured ? PIECE_VALUES[a.captured] : 0;
    const bScore = b.captured ? PIECE_VALUES[b.captured] : 0;
    return bScore - aScore;
  });

  let bestMove: string | null = null;

  if (isMaximizingPlayer) {
    let maxEval = -Infinity;
    for (const move of moves) {
      game.move({ from: move.from, to: move.to, promotion: move.promotion || "q" });
      const evaluation = minimax(game, depth - 1, alpha, beta, false).score;
      game.undo();

      if (evaluation > maxEval) {
        maxEval = evaluation;
        bestMove = move.lan;
      }
      alpha = Math.max(alpha, evaluation);
      if (beta <= alpha) break;
    }
    return { score: maxEval, move: bestMove };
  } else {
    let minEval = Infinity;
    for (const move of moves) {
      game.move({ from: move.from, to: move.to, promotion: move.promotion || "q" });
      const evaluation = minimax(game, depth - 1, alpha, beta, true).score;
      game.undo();

      if (evaluation < minEval) {
        minEval = evaluation;
        bestMove = move.lan;
      }
      beta = Math.min(beta, evaluation);
      if (beta <= alpha) break;
    }
    return { score: minEval, move: bestMove };
  }
}

export function getBestMove(game: Chess, difficulty: "easy" | "medium" | "hard"): string | null {
  const moves = game.moves({ verbose: true });
  if (moves.length === 0) return null;

  const activeColor = game.turn();
  const isMaximizing = activeColor === "w";

  if (difficulty === "easy") {
    if (Math.random() < 0.4) {
      const randomIdx = Math.floor(Math.random() * moves.length);
      return moves[randomIdx].lan;
    }
    return minimax(game, 1, -Infinity, Infinity, isMaximizing).move;
  }

  if (difficulty === "medium") {
    if (Math.random() < 0.15) {
      const sortedMoves = [...moves].map(m => {
        game.move({ from: m.from, to: m.to, promotion: m.promotion || "q" });
        const val = evaluateBoard(game);
        game.undo();
        return { lan: m.lan, val };
      });
      sortedMoves.sort((a, b) => isMaximizing ? b.val - a.val : a.val - b.val);
      const pickIdx = Math.min(Math.floor(Math.random() * 3), sortedMoves.length - 1);
      return sortedMoves[pickIdx].lan;
    }
    return minimax(game, 2, -Infinity, Infinity, isMaximizing).move;
  }

  return minimax(game, 3, -Infinity, Infinity, isMaximizing).move;
}
class SoundEffectsManager {
  private ctx: AudioContext | null = null;
  private isMuted: boolean = false;

  private initContext() {
    if (!this.ctx) {
      // @ts-ignore
      const AudioCtx = window.AudioContext || window.webkitAudioContext;
      if (AudioCtx) this.ctx = new AudioCtx();
    }
    if (this.ctx && this.ctx.state === "suspended") {
      this.ctx.resume();
    }
  }

  toggleMute() {
    this.isMuted = !this.isMuted;
    return this.isMuted;
  }

  getMuteState() {
    return this.isMuted;
  }

  playMove() {
    if (this.isMuted) return;
    this.initContext();
    if (!this.ctx) return;

    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc.type = "sine";
    osc.frequency.setValueAtTime(320, this.ctx.currentTime);
    osc.frequency.exponentialRampToValueAtTime(150, this.ctx.currentTime + 0.08);

    gain.gain.setValueAtTime(0.12, this.ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + 0.08);

    osc.connect(gain);
    gain.connect(this.ctx.destination);
    osc.start();
    osc.stop(this.ctx.currentTime + 0.08);
  }

  playCapture() {
    if (this.isMuted) return;
    this.initContext();
    if (!this.ctx) return;

    const osc1 = this.ctx.createOscillator();
    const osc2 = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc1.type = "triangle";
    osc1.frequency.setValueAtTime(450, this.ctx.currentTime);
    osc1.frequency.exponentialRampToValueAtTime(220, this.ctx.currentTime + 0.06);

    osc2.type = "sine";
    osc2.frequency.setValueAtTime(380, this.ctx.currentTime + 0.03);
    osc2.frequency.exponentialRampToValueAtTime(180, this.ctx.currentTime + 0.12);

    gain.gain.setValueAtTime(0.15, this.ctx.currentTime);
    gain.gain.setValueAtTime(0.12, this.ctx.currentTime + 0.03);
    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + 0.15);

    osc1.connect(gain);
    osc2.connect(gain);
    gain.connect(this.ctx.destination);

    osc1.start();
    osc1.stop(this.ctx.currentTime + 0.06);
    osc2.start(this.ctx.currentTime + 0.03);
    osc2.stop(this.ctx.currentTime + 0.15);
  }

  playCheck() {
    if (this.isMuted) return;
    this.initContext();
    if (!this.ctx) return;

    const osc1 = this.ctx.createOscillator();
    const osc2 = this.ctx.createOscillator();
    const gain = this.ctx.createGain();

    osc1.type = "triangle";
    osc1.frequency.setValueAtTime(261.63, this.ctx.currentTime);
    osc1.frequency.linearRampToValueAtTime(277.18, this.ctx.currentTime + 0.25);

    osc2.type = "sawtooth";
    osc2.frequency.setValueAtTime(130.81, this.ctx.currentTime);
    osc2.frequency.linearRampToValueAtTime(138.59, this.ctx.currentTime + 0.25);

    const filter = this.ctx.createBiquadFilter();
    filter.type = "lowpass";
    filter.frequency.setValueAtTime(400, this.ctx.currentTime);

    gain.gain.setValueAtTime(0.08, this.ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + 0.28);

    osc1.connect(filter);
    osc2.connect(filter);
    filter.connect(gain);
    gain.connect(this.ctx.destination);

    osc1.start();
    osc2.start();
    osc1.stop(this.ctx.currentTime + 0.28);
    osc2.stop(this.ctx.currentTime + 0.28);
  }

  playGameOverWin() {
    if (this.isMuted) return;
    this.initContext();
    if (!this.ctx) return;

    const freqs = [261.63, 329.63, 392.00, 523.25];
    const now = this.ctx.currentTime;

    freqs.forEach((freq, idx) => {
      const osc = this.ctx!.createOscillator();
      const gain = this.ctx!.createGain();

      osc.type = "sine";
      osc.frequency.setValueAtTime(freq, now + idx * 0.08);

      gain.gain.setValueAtTime(0, now);
      gain.gain.linearRampToValueAtTime(0.08, now + idx * 0.08 + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 0.8 + idx * 0.08);

      osc.connect(gain);
      gain.connect(this.ctx!.destination);

      osc.start(now + idx * 0.08);
      osc.stop(now + 0.8 + idx * 0.08);
    });
  }

  playGameOverLose() {
    if (this.isMuted) return;
    this.initContext();
    if (!this.ctx) return;

    const freqs = [220.00, 196.00, 164.81, 110.00];
    const now = this.ctx.currentTime;

    freqs.forEach((freq, idx) => {
      const osc = this.ctx!.createOscillator();
      const gain = this.ctx!.createGain();

      osc.type = "sawtooth";
      osc.frequency.setValueAtTime(freq, now + idx * 0.1);

      const filter = this.ctx!.createBiquadFilter();
      filter.type = "lowpass";
      filter.frequency.setValueAtTime(250, now);

      gain.gain.setValueAtTime(0, now);
      gain.gain.linearRampToValueAtTime(0.08, now + idx * 0.1 + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.001, now + 1.2);

      osc.connect(filter);
      filter.connect(gain);
      gain.connect(this.ctx!.destination);

      osc.start(now + idx * 0.1);
      osc.stop(now + 1.2);
    });
  }
}

export const sounds = new SoundEffectsManager();
import React from "react";

interface PieceProps {
  color: "w" | "b";
  className?: string;
}

export const Pawn: React.FC<PieceProps> = ({ color, className = "w-full h-full" }) => {
  const isWhite = color === "w";
  const fill = isWhite ? "#ffffff" : "#1e1b4b";
  const stroke = isWhite ? "#1e1b4b" : "#ffffff";
  return (
    <svg viewBox="0 0 45 45" className={className} xmlns="http://www.w3.org/2000/svg">
      <path d="M22.5 9c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zM22.5 18c-3.86 0-7 3.14-7 7v4h14v-4c0-3.86-3.14-7-7-7zM12 32h21v3H12z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
    </svg>
  );
};

export const Knight: React.FC<PieceProps> = ({ color, className = "w-full h-full" }) => {
  const isWhite = color === "w";
  const fill = isWhite ? "#ffffff" : "#1e1b4b";
  const stroke = isWhite ? "#1e1b4b" : "#ffffff";
  return (
    <svg viewBox="0 0 45 45" className={className} xmlns="http://www.w3.org/2000/svg">
      <path d="M 22,10 C 22,10 19,11 16,15 C 13,19 13,23 13,23 C 13,23 14.5,20 18.5,20 C 18.5,20 17,23 16,28 C 15,33 19,34 19,34 C 19,34 21,30 23,30 C 25,30 25,31 25,33 C 25,35 21,35 21,35 C 21,35 25.5,36 29,33 C 32.5,30 32.5,23 31.5,19 C 30.5,15 26.5,11 22,10 z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <circle cx="17.5" cy="16.5" r="1.5" fill={stroke} />
    </svg>
  );
};

export const Bishop: React.FC<PieceProps> = ({ color, className = "w-full h-full" }) => {
  const isWhite = color === "w";
  const fill = isWhite ? "#ffffff" : "#1e1b4b";
  const stroke = isWhite ? "#1e1b4b" : "#ffffff";
  return (
    <svg viewBox="0 0 45 45" className={className} xmlns="http://www.w3.org/2000/svg">
      <path d="M22.5 8s-5 4-5 8.5c0 1.5 1 2.5 2 4.5-.5.5-1 1.5-1 2.5 0 2.5 2 4 4 4s4-1.5 4-4c0-1-.5-2-1-2.5 1-2 2-3 2-4.5C27.5 12 22.5 8 22.5 8z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <path d="M17.5 29.5h10M15 32.5h15v2H15z" stroke={stroke} strokeWidth="1.5" strokeLinecap="round" />
      <circle cx="22.5" cy="5" r="1.5" fill={stroke} />
      <path d="M22.5 11v5M20 13.5h5" stroke={stroke} strokeWidth="1.5" />
    </svg>
  );
};

export const Rook: React.FC<PieceProps> = ({ color, className = "w-full h-full" }) => {
  const isWhite = color === "w";
  const fill = isWhite ? "#ffffff" : "#1e1b4b";
  const stroke = isWhite ? "#1e1b4b" : "#ffffff";
  return (
    <svg viewBox="0 0 45 45" className={className} xmlns="http://www.w3.org/2000/svg">
      <path d="M12 12h21v4H12zM14 16h17v13H14zM11 29h23v4H11z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <path d="M15 12v4M20 12v4M25 12v4M30 12v4" stroke={stroke} strokeWidth="1.5" />
      <path d="M12 33h21v2.5H12z" fill={fill} stroke={stroke} strokeWidth="1.5" />
    </svg>
  );
};

export const Queen: React.FC<PieceProps> = ({ color, className = "w-full h-full" }) => {
  const isWhite = color === "w";
  const fill = isWhite ? "#ffffff" : "#1e1b4b";
  const stroke = isWhite ? "#1e1b4b" : "#ffffff";
  return (
    <svg viewBox="0 0 45 45" className={className} xmlns="http://www.w3.org/2000/svg">
      <path d="M12 33h21v2.5H12zM14 29.5h17v3H14z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <path d="M13.5 30l-2.5-17.5 7.5 10 4-13.5 4 13.5 7.5-10-2.5 17.5z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <circle cx="11" cy="12.5" r="1.5" fill={stroke} />
      <circle cx="18.5" cy="22.5" r="1.5" fill={stroke} />
      <circle cx="22.5" cy="9" r="1.5" fill={stroke} />
      <circle cx="26.5" cy="22.5" r="1.5" fill={stroke} />
      <circle cx="34" cy="12.5" r="1.5" fill={stroke} />
    </svg>
  );
};

export const King: React.FC<PieceProps> = ({ color, className = "w-full h-full" }) => {
  const isWhite = color === "w";
  const fill = isWhite ? "#ffffff" : "#1e1b4b";
  const stroke = isWhite ? "#1e1b4b" : "#ffffff";
  return (
    <svg viewBox="0 0 45 45" className={className} xmlns="http://www.w3.org/2000/svg">
      <path d="M12 33h21v2.5H12zM14 29.5h17v3H14z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <path d="M14 29.5c0 0-3-11.5 3-11.5s5.5 4.5 5.5 4.5 2.5-4.5 5.5-4.5 3 11.5 3 11.5H14z" fill={fill} stroke={stroke} strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/>
      <path d="M22.5 10v6M19.5 13h6" stroke={stroke} strokeWidth="1.5" strokeLinecap="round" />
      <circle cx="22.5" cy="7.5" r="1" fill={stroke} />
    </svg>
  );
};

interface ChessPieceProps {
  type: string;
  color: "w" | "b";
  className?: string;
}

export const ChessPiece: React.FC<ChessPieceProps> = ({ type, color, className }) => {
  switch (type.toLowerCase()) {
    case "p": return <Pawn color={color} className={className} />;
    case "n": return <Knight color={color} className={className} />;
    case "b": return <Bishop color={color} className={className} />;
    case "r": return <Rook color={color} className={className} />;
    case "q": return <Queen color={color} className={className} />;
    case "k": return <King color={color} className={className} />;
    default: return null;
  }
};import React, { useState, useEffect, useRef } from "react";
import { Chess, Square } from "chess.js";
import { 
  Volume2, 
  VolumeX, 
  RotateCcw, 
  Undo2, 
  User, 
  Cpu, 
  Trophy, 
  Clock, 
  Sparkles,
  HelpCircle,
  ArrowRightLeft,
  Crown
} from "lucide-react";
import { ChessPiece } from "./ChessPieces";
import { getBestMove, evaluateBoard } from "../utils/chessAI";
import { sounds } from "../utils/sound";

interface BoardTheme {
  id: string;
  name: string;
  light: string;
  dark: string;
  selected: string;
  moves: string;
  check: string;
}

const BOARD_THEMES: BoardTheme[] = [
  {
    id: "sophisticated",
    name: "Classic Ivory & Charcoal",
    light: "bg-[#e0dcd0] text-[#1a1a1a]",
    dark: "bg-[#4a4a4a] text-[#e0dcd0]",
    selected: "ring-4 ring-[#e0dcd0] ring-offset-2 ring-offset-neutral-900 bg-[#e0dcd0]/30",
    moves: "bg-[#e0dcd0]/20 ring-2 ring-[#e0dcd0]/40",
    check: "bg-red-500/50 shadow-[0_0_20px_rgba(239,68,68,0.8)] animate-pulse",
  },
  {
    id: "emerald",
    name: "Emerald Forest",
    light: "bg-[#eeeed2] text-[#769656]",
    dark: "bg-[#769656] text-[#eeeed2]",
    selected: "ring-4 ring-emerald-400 ring-inset bg-emerald-300/40",
    moves: "bg-emerald-500/30 ring-2 ring-emerald-400/50",
    check: "bg-red-500/50 shadow-[0_0_20px_rgba(239,68,68,0.8)] animate-pulse",
  }
];

export const ChessGame: React.FC = () => {
  const gameRef = useRef<Chess>(new Chess());
  const [board, setBoard] = useState(gameRef.current.board());
  const [fen, setFen] = useState(gameRef.current.fen());
  const [selectedSquare, setSelectedSquare] = useState<Square | null>(null);
  const [possibleMoves, setPossibleMoves] = useState<Square[]>([]);
  const [lastMove, setLastMove] = useState<{ from: string; to: string } | null>(null);
  const [kingInCheckSquare, setKingInCheckSquare] = useState<string | null>(null);

  const [gameMode, setGameMode] = useState<"pass-and-play" | "ai">("ai");
  const [difficulty, setDifficulty] = useState<"easy" | "medium" | "hard">("medium");
  const [playerColor, setPlayerColor] = useState<"w" | "b">("w");
  const [boardTheme, setBoardTheme] = useState<BoardTheme>(BOARD_THEMES[0]);
  const [isFlipped, setIsFlipped] = useState<boolean>(false);
  const [isMuted, setIsMuted] = useState<boolean>(false);

  const [moveHistory, setMoveHistory] = useState<string[]>([]);
  const [capturedPieces, setCapturedPieces] = useState<{ w: string[]; b: string[] }>({ w: [], b: [] });
  const [materialAdvantage, setMaterialAdvantage] = useState<number>(0);
  
  const [gameStatus, setGameStatus] = useState<"active" | "checkmate" | "draw" | "stalemate" | "threefold" | "insufficient" | "timeout">("active");
  const [winner, setWinner] = useState<"w" | "b" | "draw" | null>(null);
  const [isAiThinking, setIsAiThinking] = useState<boolean>(false);
  const [promotionPending, setPromotionPending] = useState<{ from: string; to: string } | null>(null);

  const [timeControl, setTimeControl] = useState<number>(600);
  const [whiteTime, setWhiteTime] = useState<number>(600);
  const [blackTime, setBlackTime] = useState<number>(600);
  const [isTimerActive, setIsTimerActive] = useState<boolean>(false);
  const timerIntervalRef = useRef<NodeJS.Timeout | null>(null);

  useEffect(() => {
    if (gameMode === "ai") setIsFlipped(playerColor === "b");
  }, [playerColor, gameMode]);

  useEffect(() => {
    if (sounds.getMuteState() !== isMuted) sounds.toggleMute();
  }, [isMuted]);

  useEffect(() => {
    const game = gameRef.current;
    if (game.inCheck()) {
      sounds.playCheck();
      const currentTurn = game.turn();
      const currentBoard = game.board();
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const piece = currentBoard[r][c];
          if (piece && piece.type === "k" && piece.color === currentTurn) {
            setKingInCheckSquare(`${String.fromCharCode(97 + c)}${8 - r}`);
            break;
          }
        }
      }
    } else {
      setKingInCheckSquare(null);
    }

    if (game.isGameOver()) {
      setIsTimerActive(false);
      if (game.isCheckmate()) {
        setGameStatus("checkmate");
        const activeWinner = game.turn() === "w" ? "b" : "w";
        setWinner(activeWinner);
        sounds.playGameOverWin();
      } else if (game.isStalemate()) {
        setGameStatus("stalemate");
        setWinner("draw");
      } else if (game.isDraw()) {
        setGameStatus("draw");
        setWinner("draw");
      }
    }

    setMoveHistory(game.history());
    calculateCapturedAndBalance();
  }, [fen]);

  useEffect(() => {
    if (isTimerActive && gameStatus === "active") {
      timerIntervalRef.current = setInterval(() => {
        const turn = gameRef.current.turn();
        if (turn === "w") {
          setWhiteTime((p) => (p <= 1 ? (handleTimeout("w"), 0) : p - 1));
        } else {
          setBlackTime((p) => (p <= 1 ? (handleTimeout("b"), 0) : p - 1));
        }
      }, 1000);
    } else {
      if (timerIntervalRef.current) clearInterval(timerIntervalRef.current);
    }
    return () => { if (timerIntervalRef.current) clearInterval(timerIntervalRef.current); };
  }, [isTimerActive, gameStatus]);

  useEffect(() => {
    if (gameMode === "ai" && gameStatus === "active") {
      const activeTurn = gameRef.current.turn();
      if (activeTurn !== playerColor && !isAiThinking) {
        setIsAiThinking(true);
        const aiDelay = setTimeout(() => {
          const game = gameRef.current;
          const bestMoveLan = getBestMove(game, difficulty);
          
          if (bestMoveLan) {
            const from = bestMoveLan.slice(0, 2);
            const to = bestMoveLan.slice(2, 4);
            const promotion = bestMoveLan.length > 4 ? bestMoveLan.charAt(4) : "q";
            const destPiece = game.get(to as Square);
            
            try {
              game.move({ from, to, promotion });
              setLastMove({ from, to });
              if (destPiece) sounds.playCapture(); else sounds.playMove();
              setBoard(game.board());
              setFen(game.fen());
              if (timeControl > 0 && !isTimerActive) setIsTimerActive(true);
            } catch (err) {
              console.error(err);
            }
          }
          setIsAiThinking(false);
        }, 600);
        return () => clearTimeout(aiDelay);
      }
    }
  }, [fen, gameMode, playerColor, gameStatus, difficulty, isAiThinking]);

  const calculateCapturedAndBalance = () => {
    const initialCounts: Record<string, number> = { p: 8, n: 2, b: 2, r: 2, q: 1 };
    const currentCounts: Record<string, { w: number; b: number }> = {
      p: { w: 0, b: 0 }, n: { w: 0, b: 0 }, b: { w: 0, b: 0 }, r: { w: 0, b: 0 }, q: { w: 0, b: 0 }
    };

    const currentBoard = gameRef.current.board();
    for (let r = 0; r < 8; r++) {
      for (let c = 0; c < 8; c++) {
        const piece = currentBoard[r][c];
        if (piece && piece.type !== "k") currentCounts[piece.type][piece.color]++;
      }
    }

    const whiteCaptured: string[] = [];
    const blackCaptured: string[] = [];
    const pieceWeights: Record<string, number> = { p: 1, n: 3, b: 3, r: 5, q: 9 };
    let scoreAdvantage = 0;

    Object.keys(initialCounts).forEach((type) => {
      const wCapturedCount = initialCounts[type] - currentCounts[type]["w"];
      for (let i = 0; i < wCapturedCount; i++) {
        whiteCaptured.push(type);
        scoreAdvantage -= pieceWeights[type];
      }
      const bCapturedCount = initialCounts[type] - currentCounts[type]["b"];
      for (let i = 0; i < bCapturedCount; i++) {
        blackCaptured.push(type);
        scoreAdvantage += pieceWeights[type];
      }
    });

    setCapturedPieces({ w: whiteCaptured, b: blackCaptured });
    setMaterialAdvantage(scoreAdvantage);
  };

  const handleTimeout = (losingColor: "w" | "b") => {
    setIsTimerActive(false);
    setGameStatus("timeout");
    setWinner(losingColor === "w" ? "b" : "w");
    sounds.playGameOverLose();
  };

  const handleSquareClick = (squareName: string) => {
    if (gameStatus !== "active" || isAiThinking) return;
    if (gameMode === "ai" && gameRef.current.turn() !== playerColor) return;

    const game = gameRef.current;
    const clickedSquare = squareName as Square;
    const clickedPiece = game.get(clickedSquare);

    if (selectedSquare === clickedSquare) {
      setSelectedSquare(null);
      setPossibleMoves([]);
      return;
    }

    if (clickedPiece && clickedPiece.color === game.turn()) {
      setSelectedSquare(clickedSquare);
      const moves = game.moves({ square: clickedSquare, verbose: true });
      setPossibleMoves(moves.map((m) => m.to as Square));
      return;
    }

    if (selectedSquare && possibleMoves.includes(clickedSquare)) {
      const originalPiece = game.get(selectedSquare);
      const rank = parseInt(squareName.charAt(1));
      const isPawnPromotion = originalPiece && originalPiece.type === "p" && ((originalPiece.color === "w" && rank === 8) || (originalPiece.color === "b" && rank === 1));

      if (isPawnPromotion) {
        setPromotionPending({ from: selectedSquare, to: clickedSquare });
        return;
      }
      makeMove(selectedSquare, clickedSquare);
    } else {
      setSelectedSquare(null);
      setPossibleMoves([]);
    }
  };

  const makeMove = (from: string, to: string, promotionChar: string = "q") => {
    const game = gameRef.current;
    const destPiece = game.get(to as Square);
    try {
      const moveResult = game.move({ from, to, promotion: promotionChar });
      if (moveResult) {
        setLastMove({ from, to });
        if (destPiece || moveResult.san.includes("x")) sounds.playCapture(); else sounds.playMove();
        if (timeControl > 0 && !isTimerActive) setIsTimerActive(true);
        setSelectedSquare(null);
        setPossibleMoves([]);
        setBoard(game.board());
        setFen(game.fen());
      }
    } catch (error) {
      setSelectedSquare(null);
      setPossibleMoves([]);
    }
  };

  const handlePromoSelect = (pieceChar: "q" | "r" | "b" | "n") => {
    if (promotionPending) {
      makeMove(promotionPending.from, promotionPending.to, pieceChar);
      setPromotionPending(null);
    }
  };

  const handleUndo = () => {
    if (isAiThinking) return;
    const game = gameRef.current;
    if (gameMode === "ai") {
      if (game.history().length >= 2) { game.undo(); game.undo(); sounds.playMove(); }
    } else {
      if (game.history().length >= 1) { game.undo(); sounds.playMove(); }
    }
    setSelectedSquare(null);
    setPossibleMoves([]);
    setLastMove(null);
    setGameStatus("active");
    setWinner(null);
    setBoard(game.board());
    setFen(game.fen());
  };

  const handleReset = (seconds: number = timeControl) => {
    if (timerIntervalRef.current) clearInterval(timerIntervalRef.current);
    const game = new Chess();
    gameRef.current = game;
    setBoard(game.board());
    setFen(game.fen());
    setSelectedSquare(null);
    setPossibleMoves([]);
    setLastMove(null);
    setKingInCheckSquare(null);
    setGameStatus("active");
    setWinner(null);
    setIsAiThinking(false);
    setPromotionPending(null);
    setTimeControl(seconds);
    setWhiteTime(seconds);
    setBlackTime(seconds);
    setIsTimerActive(false);
  };

  const handleResign = () => {
    setIsTimerActive(false);
    setGameStatus("timeout");
    setWinner(gameRef.current.turn() === "w" ? "b" : "w");
    sounds.playGameOverLose();
  };

  const renderMovePairs = () => {
    const pairs = [];
    for (let i = 0; i < moveHistory.length; i += 2) {
      pairs.push({ num: Math.floor(i / 2) + 1, white: moveHistory[i], black: moveHistory[i + 1] || "" });
    }
    return pairs;
  };

  return (
    <div className="flex flex-col xl:flex-row gap-6 w-full max-w-7xl mx-auto py-4 px-2 sm:px-4 text-[#e0dcd0]">
      
      <div className="flex-1 flex flex-col items-center">
        
        {/* Upper Dashboard Toolbar */}
        <div className="w-full max-w-[520px] mb-4 bg-[#151515] border border-[#2a2a2a] rounded-sm p-3 sm:p-4 flex flex-wrap items-center justify-between gap-3 shadow-lg">
          <div className="flex items-center gap-2.5">
            <span className="flex h-2 w-2 relative">
              <span className="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
              <span className="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
            </span>
            <h1 className="text-xs uppercase tracking-[0.2em] font-serif font-bold text-[#e0dcd0]">
              Arena Status / Match Active
            </h1>
          </div>

          <div className="flex items-center gap-2">
            <button
              onClick={() => setIsMuted(!isMuted)}
              className="p-1.5 sm:p-2 rounded-sm bg-[#1a1a1a] border border-[#2a2a2a] hover:bg-[#e0dcd0] hover:text-[#0a0a0a] text-[#e0dcd0]/80 transition-all duration-150 cursor-pointer"
            >
              {isMuted ? <VolumeX className="w-4 h-4" /> : <Volume2 className="w-4 h-4" />}
            </button>

            <button
              onClick={() => setIsFlipped(!isFlipped)}
              className="p-1.5 sm:p-2 rounded-sm bg-[#1a1a1a] border border-[#2a2a2a] hover:bg-[#e0dcd0] hover:text-[#0a0a0a] text-[#e0dcd0]/80 transition-all duration-150 flex items-center gap-1 text-xs uppercase tracking-wider font-serif cursor-pointer"
            >
              <ArrowRightLeft className="w-3.5 h-3.5" />
              <span className="hidden sm:inline text-[10px]">Flip</span>
            </button>

            <button
              onClick={handleUndo}
              disabled={moveHistory.length === 0}
              className="p-1.5 sm:p-2 rounded-sm bg-[#1a1a1a] border border-[#2a2a2a] hover:bg-[#e0dcd0] hover:text-[#0a0a0a] disabled:opacity-20 text-[#e0dcd0]/80 transition-all duration-150 flex items-center gap-1 text-xs uppercase tracking-wider font-serif cursor-pointer"
            >
              <Undo2 className="w-3.5 h-3.5" />
              <span className="hidden sm:inline text-[10px]">Undo</span>
            </button>
          </div>
        </div>

        {/* Top Clock Bar */}
        <div className="w-full max-w-[520px] mb-2 flex items-center justify-between px-2 text-sm text-[#e0dcd0]">
          <div className="flex items-center gap-2">
            <div className={`py-1 px-2.5 rounded-sm text-[11px] font-serif uppercase tracking-widest font-semibold transition-colors duration-200 ${
              gameRef.current.turn() === (isFlipped ? "w" : "b") ? "bg-[#e0dcd0] text-[#0a0a0a]" : "bg-[#151515] border border-[#2a2a2a] text-[#e0dcd0]/50"
            }`}>
              {gameMode === "ai" ? (playerColor === (isFlipped ? "w" : "b") ? <User className="w-3.5 h-3.5 inline mr-1" /> : <Cpu className="w-3.5 h-3.5 inline mr-1" />) : <User className="w-3.5 h-3.5 inline mr-1" />}
              <span>{isFlipped ? "White" : "Black"}</span>
            </div>
            <div className="flex items-center gap-0.5 ml-2 min-h-[24px]">
              {(isFlipped ? capturedPieces.w : capturedPieces.b).slice(0, 12).map((p, idx) => (
                <div key={idx} className="w-4 h-4 opacity-75"><ChessPiece type={p} color={isFlipped ? "w" : "b"} /></div>
              ))}
            </div>
          </div>
          {timeControl > 0 && (
            <div className={`flex items-center gap-1.5 px-3 py-1 rounded-sm font-mono text-sm border ${
              gameRef.current.turn() === (isFlipped ? "w" : "b") ? "bg-[#e0dcd0] text-[#0a0a0a] border-[#e0dcd0] font-bold" : "bg-[#151515] text-[#e0dcd0]/50 border-[#2a2a2a]"
            }`}>
              <Clock className="w-3.5 h-3.5" />
              <span>{Math.floor((isFlipped ? whiteTime : blackTime) / 60)}:{String((isFlipped ? whiteTime : blackTime) % 60).padStart(2, "0")}</span>
            </div>
          )}
        </div>

        {/* 8x8 Board Container */}
        <div className="w-full max-w-[520px] aspect-square bg-[#151515] p-2 sm:p-3 rounded-sm shadow-[0_0_50px_rgba(0,0,0,0.6)] border border-[#2a2a2a] relative">
          <div className="w-full h-full grid grid-cols-8 grid-rows-8 rounded-sm overflow-hidden border-2 border-[#252525] select-none touch-manipulation">
            {Array.from({ length: 8 }, (_, rIdx) => {
              const r = isFlipped ? rIdx : 7 - rIdx;
              return Array.from({ length: 8 }, (_, cIdx) => {
                const c = isFlipped ? 7 - cIdx : cIdx;
                const piece = board[r][c];
                const fileLetter = String.fromCharCode(97 + c);
                const rankNumber = r + 1;
                const squareName = `${fileLetter}${rankNumber}`;

                const isDarkSquare = (r + c) % 2 === 0;
                const isSelected = selectedSquare === squareName;
                const isPossibleDest = possibleMoves.includes(squareName as Square);
                const isLastSrc = lastMove?.from === squareName;
                const isLastDst = lastMove?.to === squareName;
                const isKingCheck = kingInCheckSquare === squareName;

                let squareHighlight = "";
                if (isSelected) squareHighlight = boardTheme.selected;
                else if (isPossibleDest) squareHighlight = boardTheme.moves;
                else if (isLastSrc || isLastDst) squareHighlight = "bg-amber-400/15 shadow-[inset_0_0_8px_rgba(224,220,208,0.3)]";
                if (isKingCheck) squareHighlight = boardTheme.check;

                return (
                  <div
                    key={squareName}
                    onClick={() => handleSquareClick(squareName)}
                    className={`relative flex items-center justify-center cursor-pointer transition-all duration-150 aspect-square ${
                      isDarkSquare ? boardTheme.dark : boardTheme.light
                    } ${squareHighlight}`}
                  >
                    {piece && (
                      <div className="w-[85%] h-[85%] flex items-center justify-center transform active:scale-95 transition-transform">
                        <ChessPiece type={piece.type} color={piece.color} />
                      </div>
                    )}
                    {isPossibleDest && !piece && (
                      <div className="absolute w-[25%] h-[25%] rounded-full bg-[#e0dcd0]/60"></div>
                    )}
                    {rIdx === 7 && <span className="absolute bottom-0.5 right-1 text-[8px] font-mono opacity-30 uppercase">{fileLetter}</span>}
                    {cIdx === 0 && <span className="absolute top-0.5 left-1 text-[8px] font-mono opacity-30">{rankNumber}</span>}
                  </div>
                );
              });
            })}
          </div>

          {/* Promotion Modal */}
          {promotionPending && (
            <div className="absolute inset-0 bg-[#0a0a0ac0] backdrop-blur-md rounded-sm flex flex-col items-center justify-center z-20 p-4 text-center">
              <div className="bg-[#151515] border border-[#2a2a2a] p-6 rounded-sm shadow-2xl max-w-sm w-full">
                <Crown className="w-10 h-10 text-[#e0dcd0] mx-auto mb-3" />
                <h3 className="text-sm font-serif font-bold uppercase tracking-wider text-[#e0dcd0] mb-1">Pawn Promotion</h3>
                <div className="grid grid-cols-4 gap-3">
                  {[
                    { type: "q", label: "Queen" }, { type: "r", label: "Rook" }, { type: "b", label: "Bishop" }, { type: "n", label: "Knight" }
                  ].map((option) => (
                    <button key={option.type} onClick={() => handlePromoSelect(option.type as any)} className="flex flex-col items-center justify-center p-2 rounded-sm border border-[#2a2a2a] bg-[#1a1a1a] hover:bg-[#e0dcd0] hover:text-[#0a0a0a] cursor-pointer">
                      <div className="w-10 h-10"><ChessPiece type={option.type} color={gameRef.current.turn()} /></div>
                      <span className="text-[9px] mt-1 font-mono">{option.label}</span>
                    </button>
                  ))}
                </div>
              </div>
            </div>
          )}

          {/* Game Over Modal */}
          {gameStatus !== "active" && (
            <div className="absolute inset-0 bg-[#0a0a0af0] backdrop-blur-md rounded-sm flex flex-col items-center justify-center z-20 p-4 text-center">
              <div className="bg-[#151515] border border-[#2a2a2a] p-6 rounded-sm shadow-2xl max-w-sm w-full relative">
                <Trophy className="w-12 h-12 text-[#e0dcd0] mx-auto mb-3" />
                <h2 className="text-lg font-serif font-bold uppercase tracking-widest text-[#e0dcd0] mb-1">Match Concluded</h2>
                <p className="text-xs text-[#e0dcd0]/60 mb-5 font-serif italic">{gameStatus.toUpperCase()}</p>
                <button onClick={() => handleReset()} className="w-full py-2 px-4 bg-[#e0dcd0] hover:bg-white text-[#0a0a0a] font-serif uppercase tracking-wider font-semibold rounded-sm cursor-pointer">Play Again</button>
              </div>
            </div>
          )}

          {/* AI Loader */}
          {isAiThinking && (
            <div className="absolute top-4 left-4 bg-[#e0dcd0] border border-white text-[#0a0a0a] px-3 py-1.5 rounded-sm flex items-center gap-2 text-[11px] font-mono font-medium">
              <Sparkles className="w-3.5 h-3.5 animate-spin" />
              <span className="uppercase tracking-wider">AI Thinking...</span>
            </div>
          )}
        </div>

        {/* Bottom Clock Bar */}
        <div className="w-full max-w-[520px] mt-2 flex items-center justify-between px-2 text-sm text-[#e0dcd0]">
          <div className="flex items-center gap-2">
            <div className={`py-1 px-2.5 rounded-sm text-[11px] font-serif uppercase tracking-widest font-semibold transition-colors duration-200 ${
              gameRef.current.turn() === (isFlipped ? "b" : "w") ? "bg-[#e0dcd0] text-[#0a0a0a]" : "bg-[#151515] border border-[#2a2a2a] text-[#e0dcd0]/50"
            }`}>
              {gameMode === "ai" ? (playerColor === (isFlipped ? "b" : "w") ? <User className="w-3.5 h-3.5 inline mr-1" /> : <Cpu className="w-3.5 h-3.5 inline mr-1" />) : <User className="w-3.5 h-3.5 inline mr-1" />}
              <span>{isFlipped ? "Black" : "White"}</span>
            </div>
            <div className="flex items-center gap-0.5 ml-2 min-h-[24px]">
              {(isFlipped ? capturedPieces.b : capturedPieces.w).slice(0, 12).map((p, idx) => (
                <div key={idx} className="w-4 h-4 opacity-75"><ChessPiece type={p} color={isFlipped ? "b" : "w"} /></div>
              ))}
            </div>
          </div>
          {timeControl > 0 && (
            <div className={`flex items-center gap-1.5 px-3 py-1 rounded-sm font-mono text-sm border ${
              gameRef.current.turn() === (isFlipped ? "b" : "w") ? "bg-[#e0dcd0] text-[#0a0a0a] border-[#e0dcd0] font-bold" : "bg-[#151515] text-[#e0dcd0]/50 border-[#2a2a2a]"
            }`}>
              <Clock className="w-3.5 h-3.5" />
              <span>{Math.floor((isFlipped ? blackTime : whiteTime) / 60)}:{String((isFlipped ? blackTime : whiteTime) % 60).padStart(2, "0")}</span>
            </div>
          )}
        </div>

      </div>

      {/* Settings Card & Panel */}
      <div className="w-full xl:w-[380px] flex flex-col gap-5">
        <div className="bg-[#151515] border border-[#2a2a2a] rounded-sm p-5 shadow-xl flex flex-col gap-4">
          <div>
            <label className="text-[10px] font-mono uppercase tracking-[0.2em] text-[#e0dcd0]/50 block mb-2 font-semibold">Game Mode</label>
            <div className="grid grid-cols-2 gap-2 bg-[#0a0a0a] p-1 rounded-sm border border-[#2a2a2a]">
              <button onClick={() => { setGameMode("ai"); handleReset(); }} className={`py-1.5 px-3 rounded-sm flex items-center justify-center gap-1.5 text-xs font-serif uppercase tracking-wider cursor-pointer ${gameMode === "ai" ? "bg-[#e0dcd0] text-[#0a0a0a] font-bold" : "text-[#e0dcd0]/50"}`}>
                <Cpu className="w-3.5 h-3.5" /> AI Engine
              </button>
              <button onClick={() => { setGameMode("pass-and-play"); handleReset(); }} className={`py-1.5 px-3 rounded-sm flex items-center justify-center gap-1.5 text-xs font-serif uppercase tracking-wider cursor-pointer ${gameMode === "pass-and-play" ? "bg-[#e0dcd0] text-[#0a0a0a] font-bold" : "text-[#e0dcd0]/50"}`}>
                <User className="w-3.5 h-3.5" /> Pass & Play
              </button>
            </div>
          </div>

          {gameMode === "ai" && (
            <div className="flex flex-col gap-3.5 border-t border-[#2a2a2a] pt-3 animate-fade-in">
              <div>
                <label className="text-[10px] font-mono uppercase tracking-[0.2em] text-[#e0dcd0]/50 block mb-2 font-semibold">AI Difficulty</label>
                <div className="grid grid-cols-3 gap-1 bg-[#0a0a0a] p-1 rounded-sm border border-[#2a2a2a]">
                  {(["easy", "medium", "hard"] as const).map((level) => (
                    <button key={level} onClick={() => setDifficulty(level)} className={`py-1 px-2 rounded-sm text-[11px] capitalize font-serif cursor-pointer ${difficulty === level ? "bg-[#e0dcd0]/15 text-[#e0dcd0] border border-[#e0dcd0]/30" : "text-[#e0dcd0]/40 border-transparent"}`}>{level}</button>
                  ))}
                </div>
              </div>
              <div>
                <label className="text-[10px] font-mono uppercase tracking-[0.2em] text-[#e0dcd0]/50 block mb-2 font-semibold">Piece Color</label>
                <div className="grid grid-cols-2 gap-2">
                  <button onClick={() => { setPlayerColor("w"); handleReset(); }} className={`py-1.5 px-3 rounded-sm border flex items-center justify-center gap-2 text-xs font-serif uppercase tracking-wider cursor-pointer ${playerColor === "w" ? "bg-[#e0dcd0] text-[#0a0a0a] font-bold" : "bg-[#0a0a0a] border-[#2a2a2a] text-[#e0dcd0]/50"}`}>White</button>
                  <button onClick={() => { setPlayerColor("b"); handleReset(); }} className={`py-1.5 px-3 rounded-sm border flex items-center justify-center gap-2 text-xs font-serif uppercase tracking-wider cursor-pointer ${playerColor === "b" ? "bg-[#e0dcd0] text-[#0a0a0a] font-bold" : "bg-[#0a0a0a] border-[#2a2a2a] text-[#e0dcd0]/50"}`}>Black</button>
                </div>
              </div>
            </div>
          )}

          <div className="border-t border-[#2a2a2a] pt-3">
            <label className="text-[10px] font-mono uppercase tracking-[0.2em] text-[#e0dcd0]/50 block mb-2 font-semibold">Match Clock</label>
            <div className="grid grid-cols-4 gap-1.5">
              {[{ label: "None", val: 0 }, { label: "1m", val: 60 }, { label: "5m", val: 300 }, { label: "10m", val: 600 }].map((p) => (
                <button key={p.val} onClick={() => handleReset(p.val)} className={`py-1 rounded-sm text-[10px] font-mono border cursor-pointer ${timeControl === p.val ? "bg-[#e0dcd0] text-[#0a0a0a]" : "bg-[#0a0a0a] border-[#2a2a2a] text-[#e0dcd0]/40"}`}>{p.label}</button>
              ))}
            </div>
          </div>
        </div>

        {/* Moves History Card */}
        <div className="bg-[#151515] border border-[#2a2a2a] rounded-sm p-4 shadow-xl flex-1 flex flex-col min-h-[220px]">
          <div className="flex items-center justify-between border-b border-[#2a2a2a] pb-2.5 mb-3">
            <h2 className="text-[10px] font-mono uppercase tracking-[0.2em] text-[#e0dcd0]/50 flex items-center gap-1.5">
              <span>Match History</span>
              <span className="bg-[#2a2a2a] text-[#e0dcd0] px-1.5 py-0.5 rounded-sm text-[9px] font-mono">{moveHistory.length} Moves</span>
            </h2>
            {gameStatus === "active" && <button onClick={handleResign} className="text-[9px] text-rose-400 bg-rose-500/10 border border-rose-950 px-2 py-0.5 rounded-sm uppercase font-mono cursor-pointer">Resign</button>}
          </div>

          <div className="flex-1 overflow-y-auto max-h-[180px] xl:max-h-[280px]">
            {moveHistory.length === 0 ? (
              <div className="h-full flex flex-col items-center justify-center text-center text-[#e0dcd0]/40 py-6">
                <HelpCircle className="w-8 h-8 opacity-30 mb-1" />
                <p className="text-xs font-serif italic">No moves recorded yet.</p>
              </div>
            ) : (
              <div className="space-y-1 font-mono text-xs">
                {renderMovePairs().map((pair) => (
                  <div key={pair.num} className="grid grid-cols-12 py-1 px-1.5 rounded-sm hover:bg-[#202020]">
                    <span className="col-span-2 text-[#e0dcd0]/40 font-bold">{pair.num}.</span>
                    <span className="col-span-5 text-[#e0dcd0]/90 font-semibold">{pair.white}</span>
                    <span className="col-span-5 text-[#e0dcd0]/60">{pair.black || "..."}</span>
                  </div>
                ))}
              </div>
            )}
          </div>

          <div className="grid grid-cols-2 gap-2 border-t border-[#2a2a2a] pt-3 mt-3">
            <button onClick={() => handleReset()} className="py-1.5 px-3 bg-[#1a1a1a] hover:bg-[#e0dcd0] hover:text-[#0a0a0a] text-[#e0dcd0] text-[11px] font-serif uppercase tracking-wider font-semibold rounded-sm border border-[#2a2a2a] flex items-center justify-center gap-1.5 cursor-pointer">Reset</button>
            <button disabled={gameMode !== "ai" || gameRef.current.turn() === playerColor || isAiThinking || gameStatus !== "active"} onClick={() => setFen(gameRef.current.fen())} className="py-1.5 px-3 bg-[#e0dcd0]/10 hover:bg-[#e0dcd0]/20 disabled:bg-transparent disabled:text-[#e0dcd0]/20 text-[#e0dcd0] text-[11px] font-serif uppercase tracking-wider font-semibold rounded-sm border border-[#e0dcd0]/30 flex items-center justify-center gap-1.5 transition-all">Force Move</button>
          </div>
        </div>
      </div>
    </div>
  );
};


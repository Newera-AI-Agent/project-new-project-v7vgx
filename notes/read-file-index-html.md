# read_file — index.html

_captured 2026-08-03T08:28:32.955Z_

index.html [1-320 of 320]
1: <!DOCTYPE html>
2: <html lang="en">
3: <head>
4:   <meta charset="UTF-8">
5:   <meta name="viewport" content="width=device-width, initial-scale=1.0">
6:   <title>Flappy Bird</title>
7:   <!-- Built with NewEra -->
8:   <style>
9:     * { margin: 0; padding: 0; box-sizing: border-box; }
10:     body {
11:       background: #1a1a2e;
12:       display: flex;
13:       justify-content: center;
14:       align-items: center;
15:       height: 100vh;
16:       overflow: hidden;
17:       font-family: 'Arial', sans-serif;
18:     }
19:     #game-container {
20:       position: relative;
21:       display: flex;
22:       flex-direction: column;
23:       align-items: center;
24:     }
25:     canvas {
26:       border: 3px solid #16213e;
27:       border-radius: 8px;
28:       box-shadow: 0 0 30px rgba(0,0,0,0.5);
29:       background: #0f3460;
30:     }
31:     #score-display {
32:       position: absolute;
33:       top: 20px;
34:       color: white;
35:       font-size: 48px;
36:       font-weight: bold;
37:       text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
38:       pointer-events: none;
39:       z-index: 10;
40:     }
41:     #start-overlay {
42:       position: absolute;
43:       top: 50%;
44:       left: 50%;
45:       transform: translate(-50%, -50%);
46:       color: white;
47:       text-align: center;
48:       pointer-events: none;
49:       z-index: 10;
50:     }
51:     #start-overlay h1 {
52:       font-size: 42px;
53:       margin-bottom: 10px;
54:       text-shadow: 3px 3px 6px rgba(0,0,0,0.5);
55:     }
56:     #start-overlay p {
57:       font-size: 18px;
58:       opacity: 0.8;
59:     }
60:   </style>
61: </head>
62: <body>
63:   <div id="game-container">
64:     <canvas id="game" width="400" height="600"></canvas>
65:     <div id="score-display">0</div>
66:     <div id="start-overlay">
67:       <h1>🐦 Flappy Bird</h1>
68:       <p>Press SPACE or tap to flap</p>
69:     </div>
70:   </div>
71:   <script>
72:     const canvas = document.getElementById('game');
73:     const ctx = canvas.getContext('2d');
74:     const scoreDisplay = document.getElementById('score-display');
75:     const startOverlay = document.getElementById('start-overlay');
76: 
77:     // ---- constants ----
78:     const GRAVITY = 0.5;
79:     const FLAP_STRENGTH = -8;
80:     const PIPE_WIDTH = 60;
81:     const PIPE_GAP = 150;
82:     const PIPE_SPEED = 2.5;
83:     const PIPE_SPAWN_INTERVAL = 90; // frames
84:     const GROUND_Y = 530;
85:     const BIRD_X = 80;
86:     const BIRD_RADIUS = 18;
87: 
88:     // ---- state ----
89:     let birdY, birdVy, pipes, score, frame, gameState;
90:     let pipeTimer;
91: 
92:     function reset() {
93:       birdY = 280;
94:       birdVy = 0;
95:       pipes = [];
96:       score = 0;
97:       frame = 0;
98:       pipeTimer = 0;
99:       gameState = 'waiting'; // waiting | playing | over
100:       scoreDisplay.textContent = '0';
101:       startOverlay.style.display = 'block';
102:     }
103: 
104:     // ---- input ----
105:     function flap() {
106:       if (gameState === 'waiting') {
107:         gameState = 'playing';
108:         startOverlay.style.display = 'none';
109:         flap(); // flap on first click too
110:       } else if (gameState === 'playing') {
111:         birdVy = FLAP_STRENGTH;
112:       } else if (gameState === 'over') {
113:         reset();
114:       }
115:     }
116: 
117:     document.addEventListener('keydown', (e) => {
118:       if (e.code === 'Space') {
119:         e.preventDefault();
120:         flap();
121:       }
122:     });
123:     canvas.addEventListener('click', flap);
124:     document.addEventListener('touchstart', (e) => { e.preventDefault(); flap(); });
125: 
126:     // ---- drawing helpers ----
127:     function drawBird() {
128:       ctx.save();
129:       ctx.translate(BIRD_X, birdY);
130:       // slight tilt based on velocity
131:       const tilt = Math.min(Math.max(birdVy * 3, -30), 30);
132:       ctx.rotate((tilt * Math.PI) / 180);
133:       // body
134:       ctx.fillStyle = '#f9ca24';
135:       ctx.beginPath();
136:       ctx.arc(0, 0, BIRD_RADIUS, 0, Math.PI * 2);
137:       ctx.fill();
138:       // belly
139:       ctx.fillStyle = '#f6e58d';
140:       ctx.beginPath();
141:       ctx.arc(-4, 5, 10, 0, Math.PI * 2);
142:       ctx.fill();
143:       // eye white
144:       ctx.fillStyle = 'white';
145:       ctx.beginPath();
146:       ctx.arc(8, -5, 7, 0, Math.PI * 2);
147:       ctx.fill();
148:       // pupil
149:       ctx.fillStyle = '#2d3436';
150:       ctx.beginPath();
151:       ctx.arc(10, -5, 3.5, 0, Math.PI * 2);
152:       ctx.fill();
153:       // beak
154:       ctx.fillStyle = '#e17055';
155:       ctx.beginPath();
156:       ctx.moveTo(18, -2);
157:       ctx.lineTo(28, 1);
158:       ctx.lineTo(18, 4);
159:       ctx.closePath();
160:       ctx.fill();
161:       // wing
162:       ctx.fillStyle = '#e1b12c';
163:       ctx.beginPath();
164:       ctx.ellipse(-8, 2, 10, 6, -0.2, 0, Math.PI * 2);
165:       ctx.fill();
166:       ctx.restore();
167:     }
168: 
169:     function drawPipe(pipe) {
170:       const grad = ctx.createLinearGradient(pipe.x, 0, pipe.x + PIPE_WIDTH, 0);
171:       grad.addColorStop(0, '#27ae60');
172:       grad.addColorStop(0.5, '#2ecc71');
173:       grad.addColorStop(1, '#27ae60');
174:       ctx.fillStyle = grad;
175: 
176:       // top pipe
177:       ctx.fillRect(pipe.x, 0, PIPE_WIDTH, pipe.topHeight);
178:       // top pipe lip
179:       ctx.fillStyle = '#229954';
180:       ctx.fillRect(pipe.x - 5, pipe.topHeight - 25, PIPE_WIDTH + 10, 25);
181: 
182:       // bottom pipe
183:       ctx.fillStyle = grad;
184:       ctx.fillRect(pipe.x, pipe.bottomY, PIPE_WIDTH, canvas.height - pipe.bottomY);
185:       // bottom pipe lip
186:       ctx.fillStyle = '#229954';
187:       ctx.fillRect(pipe.x - 5, pipe.bottomY, PIPE_WIDTH + 10, 25);
188:     }
189: 
190:     function drawGround() {
191:       // ground strip
192:       ctx.fillStyle = '#8B4513';
193:       ctx.fillRect(0, GROUND_Y, canvas.width, 4);
194:       ctx.fillStyle = '#654321';
195:       ctx.fillRect(0, GROUND_Y + 4, canvas.width, canvas.height - GROUND_Y - 4);
196:     }
197: 
198:     function drawClouds() {
199:       ctx.fillStyle = 'rgba(255,255,255,0.15)';
200:       const cloudPositions = [
201:         { x: (frame * 0.5) % 500 - 50, y: 60 },
202:         { x: ((frame * 0.3 + 180) % 500) - 50, y: 130 },
203:         { x: ((frame * 0.4 + 340) % 500) - 50, y: 90 },
204:       ];
205:       for (const c of cloudPositions) {
206:         ctx.beginPath();
207:         ctx.ellipse(c.x, c.y, 35, 15, 0, 0, Math.PI * 2);
208:         ctx.ellipse(c.x + 20, c.y - 8, 25, 12, 0, 0, Math.PI * 2);
209:         ctx.ellipse(c.x + 10, c.y + 5, 30, 10, 0, 0, Math.PI * 2);
210:         ctx.fill();
211:       }
212:     }
213: 
214:     // ---- collision ----
215:     function checkCollision(pipe) {
216:       const bx = BIRD_X;
217:       const by = birdY;
218:       const r = BIRD_RADIUS;
219: 
220:       // check if bird is horizontally aligned with pipe
221:       if (bx + r > pipe.x && bx - r < pipe.x + PIPE_WIDTH) {
222:         // top pipe
223:         if (by - r < pipe.topHeight) return true;
224:         // bottom pipe
225:         if (by + r > pipe.bottomY) return true;
226:       }
227:       return false;
228:     }
229: 
230:     // ---- update ----
231:     function update() {
232:       if (gameState !== 'playing') return;
233: 
234:       // gravity
235:       birdVy += GRAVITY;
236:       birdY += birdVy;
237: 
238:       // ceiling & ground
239:       if (birdY - BIRD_RADIUS < 0) {
240:         birdY = BIRD_RADIUS;
241:         birdVy = 0;
242:       }
243:       if (birdY + BIRD_RADIUS > GROUND_Y) {
244:         gameState = 'over';
245:         startOverlay.style.display = 'block';
246:         startOverlay.innerHTML = '<h1>💥 Game Over</h1><p>Score: ' + score + '</p><p>Press SPACE or tap to retry</p>';
247:         return;
248:       }
249: 
250:       // move pipes
251:       for (let i = pipes.length - 1; i >= 0; i--) {
252:         pipes[i].x -= PIPE_SPEED;
253: 
254:         // collision
255:         if (checkCollision(pipes[i])) {
256:           gameState = 'over';
257:           startOverlay.style.display = 'block';
258:           startOverlay.innerHTML = '<h1>💥 Game Over</h1><p>Score: ' + score + '</p><p>Press SPACE or tap to retry</p>';
259:           return;
260:         }
261: 
262:         // scoring
263:         if (!pipes[i].scored && pipes[i].x + PIPE_WIDTH < BIRD_X) {
264:           pipes[i].scored = true;
265:           score++;
266:           scoreDisplay.textContent = score;
267:         }
268: 
269:         // remove off-screen
270:         if (pipes[i].x + PIPE_WIDTH < 0) {
271:           pipes.splice(i, 1);
272:         }
273:       }
274: 
275:       // spawn new pipe
276:       pipeTimer++;
277:       if (pipeTimer >= PIPE_SPAWN_INTERVAL) {
278:         pipeTimer = 0;
279:         const gapCenter = 120 + Math.random() * (GROUND_Y - PIPE_GAP - 140);
280:         pipes.push({
281:           x: canvas.width,
282:           topHeight: gapCenter - PIPE_GAP / 2,
283:           bottomY: gapCenter + PIPE_GAP / 2,
284:           scored: false,
285:         });
286:       }
287: 
288:       frame++;
289:     }
290: 
291:     // ---- render ----
292:     function draw() {
293:       // sky gradient
294:       const skyGrad = ctx.createLinearGradient(0, 0, 0, canvas.height);
295:       skyGrad.addColorStop(0, '#4facfe');
296:       skyGrad.addColorStop(1, '#00f2fe');
297:       ctx.fillStyle = skyGrad;
298:       ctx.fillRect(0, 0, canvas.width, canvas.height);
299: 
300:       drawClouds();
301: 
302:       for (const pipe of pipes) drawPipe(pipe);
303: 
304:       drawGround();
305:       drawBird();
306:     }
307: 
308:     // ---- game loop ----
309:     function gameLoop() {
310:       update();
311:       draw();
312:       requestAnimationFrame(gameLoop);
313:     }
314: 
315:     reset();
316:     gameLoop();
317:   </script>
318: </body>
319: </html>
320: 
[END OF FILE — index.html is 320 lines; you have seen all of it.]

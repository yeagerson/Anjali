
<html lang="en">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta charset="utf-8">
<title>Anjali's Building</title>
<style>
:root{--bg:#8d9095;--ink:#fff;color-scheme:light}
html,body{height:100%;margin:0;overflow:hidden;background:var(--bg)}
canvas{display:block;width:100%;height:100%;touch-action:none;cursor:grab}
canvas:active{cursor:grabbing}
p{position:fixed;left:0;right:0;margin:0;padding:0 16px;text-align:center;color:var(--ink);pointer-events:none;text-shadow:0 1px 8px #0008}
h1{position:fixed;top:calc(22px + env(safe-area-inset-top,0px));left:0;right:0;margin:0;padding:0 16px;text-align:center;color:var(--ink);font:600 clamp(22px,5vw,40px) Georgia,serif;letter-spacing:.04em;text-shadow:0 2px 12px #0007;pointer-events:none}
p{bottom:calc(18px + env(safe-area-inset-bottom,0px));font:14px system-ui,sans-serif}
button{font:600 13px system-ui,sans-serif;color:#fff;background:#1f1c1acc;border:1px solid #e2b659;border-radius:20px;padding:9px 14px;cursor:pointer;white-space:nowrap}
button[aria-pressed=true]{background:#e2b659;color:#1f1c1a}
#snd{position:fixed;right:calc(12px + env(safe-area-inset-right,0px));top:calc(74px + env(safe-area-inset-top,0px))}
#bar{position:fixed;left:0;right:0;bottom:calc(44px + env(safe-area-inset-bottom,0px));display:flex;flex-wrap:wrap;justify-content:center;gap:7px;padding:0 16px}
#fade{position:fixed;inset:0;background:#ffe9c4;opacity:0;pointer-events:none}
[hidden]{display:none!important}
@media(max-width:600px){#bar{flex-wrap:nowrap;justify-content:flex-start;overflow-x:auto;padding-bottom:4px}}
.go{background:#e2b659;color:#1f1c1a;border-color:#fff3d0}
#say{position:fixed;z-index:2;left:12px;right:12px;margin:auto;max-width:560px;top:calc(118px + env(safe-area-inset-top,0px));background:#15121ae6;color:#fff;border:1px solid #e2b659;border-radius:16px;padding:12px 16px;font:16px/1.45 system-ui,sans-serif}
#say b{display:block;color:#ffd77e;font-size:12px;margin-bottom:3px}
#quit{position:absolute;left:0;top:-46px}
#act{position:fixed;z-index:2;left:50%;transform:translateX(-50%);bottom:calc(42px + env(safe-area-inset-bottom,0px));font-size:17px;padding:15px 26px}
#meter{position:fixed;left:15%;right:15%;bottom:calc(108px + env(safe-area-inset-bottom,0px));height:10px;border-radius:9px;background:#0006;overflow:hidden}#fill{height:100%;background:#ffd77e}
.pin{position:fixed;transform:translate(-50%,-50%);box-shadow:0 0 0 5px #e2b65955}
#confetti{position:fixed;inset:0;overflow:hidden;pointer-events:none;z-index:4}#confetti i{position:absolute;top:-12px;width:8px;height:13px;animation:fall linear forwards}@keyframes fall{to{transform:translateY(110vh) rotate(700deg)}}
#end{position:fixed;inset:0;z-index:3;background:#05040af2;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:22px;text-align:center;color:#ffe3a0;animation:dim 3s both}@keyframes dim{from{opacity:0}}
#end h2{margin:0;font:700 clamp(40px,11vw,86px)/1.15 Georgia,serif;text-shadow:0 0 30px #e2b65988}#end p2{color:#fff;font:italic 18px Georgia,serif}
@media(orientation:landscape){#say{top:calc(8px + env(safe-area-inset-top,0px));max-width:480px;padding:8px 14px}#quit{top:4px;left:-62px}}
@media(orientation:landscape) and (max-width:620px){#quit{left:auto;right:4px}}
</style>
<canvas id="c" aria-label="3D birthday mansion. Drag or use arrow keys to turn it." tabindex="0"></canvas>
<h1 id="title">Happy Birthday Anjali</h1>
<div id="fade"></div>
<div id="say" hidden aria-live="polite"><b id="who"></b><span id="line"></span><button id="quit" aria-label="Leave the party">Exit</button></div>
<div id="meter" hidden><div id="fill"></div></div><button id="act" class="go" hidden></button><div id="confetti"></div>
<div id="end" hidden><h2>Happy Birthday<br>Anjali</h2><p2>From your best friend</p2><div><button id="again" class="go">Watch again</button> <button id="home">Explore the house</button></div></div>
<button id="snd">Sound on</button>
<nav id="bar" hidden></nav>
<p id="hint">Tap to open the doors · drag to turn</p>
<script>
const cv=document.getElementById('c'),gl=cv.getContext('webgl2',{antialias:true,alpha:false});
if(!gl)document.getElementById('hint').textContent='This browser cannot show 3D. Try Chrome or Safari.';
/* geometry */
const V=[];const hex=h=>[1,3,5].map(i=>parseInt(h.slice(i,i+2),16)/255);
function tri(p,n,c,m,uv){for(let i=0;i<3;i++)V.push(...p[i],...(n[i]||n[0]),...hex(c),m,...(uv?uv[i]:[0,0]))}
const sub=(a,b)=>a.map((v,i)=>v-b[i]),cross=(a,b)=>[a[1]*b[2]-a[2]*b[1],a[2]*b[0]-a[0]*b[2],a[0]*b[1]-a[1]*b[0]],norm=a=>{const l=Math.hypot(...a)||1;return a.map(v=>v/l)};
function quad(a,b,c,d,col,m=0,uv){const n=norm(cross(sub(b,a),sub(c,a)));tri([a,b,c],[n],col,m,uv&&[uv[0],uv[1],uv[2]]);tri([a,c,d],[n],col,m,uv&&[uv[0],uv[2],uv[3]])}
function box(x,y,z,w,h,d,c,m=0){const X=x+w/2,x0=x-w/2,Y=y+h,Z=z+d/2,z0=z-d/2;
 quad([x0,y,Z],[X,y,Z],[X,Y,Z],[x0,Y,Z],c,m);quad([X,y,z0],[x0,y,z0],[x0,Y,z0],[X,Y,z0],c,m);quad([X,y,Z],[X,y,z0],[X,Y,z0],[X,Y,Z],c,m);
 quad([x0,y,z0],[x0,y,Z],[x0,Y,Z],[x0,Y,z0],c,m);quad([x0,Y,Z],[X,Y,Z],[X,Y,z0],[x0,Y,z0],c,m);quad([x0,y,z0],[X,y,z0],[X,y,Z],[x0,y,Z],c,m)}
function lathe(x,y,z,prof,c,m=0,s=18){for(let j=0;j<prof.length-1;j++){const[r0,h0]=prof[j],[r1,h1]=prof[j+1];for(let i=0;i<s;i++){
 const P=(k,r,h)=>[x+r*Math.cos(k/s*6.2832),y+h,z-r*Math.sin(k/s*6.2832)],N=k=>norm([(h1-h0)*Math.cos(k/s*6.2832),r0-r1,-(h1-h0)*Math.sin(k/s*6.2832)]);
 const a=P(i,r0,h0),b=P(i+1,r0,h0),cc=P(i+1,r1,h1),d=P(i,r1,h1),na=N(i),nb=N(i+1);tri([a,b,cc],[na,nb,nb],c,m);tri([a,cc,d],[na,nb,na],c,m)}}}
function column(x,y,z,h,r){box(x,y,z,r*3,.18,r*3,'#e9e4da');lathe(x,y+.18,z,[[r*1.35,0],[r*1.35,.12],[r*1.1,.2],[r,.35],[r*.82,h-.75],[r*1.05,h-.65],[r*1.3,h-.45]],'#eeeae1');box(x,y+h-.27,z,r*3,.27,r*3,'#e9e4da')}
const stone='#d9d1c1',trim='#ece7dc',roof='#4d5560';
/* window on a wall: o=point on wall, a=wall angle */
function turn(start,a){const co=Math.cos(a),si=Math.sin(a);for(let i=start;i<V.length;i+=12)for(const k of[0,3]){const x=V[i+k],z=V[i+k+2];V[i+k]=x*co+z*si;V[i+k+2]=z*co-x*si}}
function shift(start,x,z){for(let i=start;i<V.length;i+=12){V[i]+=x;V[i+2]+=z}}
function win(x,z,a,y,w,h,ped){const s=V.length;box(0,y,.02,w,h,.08,'#ffd9a0',1);
 for(const u of[-w/2-.08,w/2+.08])box(u,y,.08,.16,h,.2,trim);box(0,y+h,.1,w+.45,.17,.28,trim);box(0,y-.17,.14,w+.5,.17,.36,trim);
 box(0,y,.08,.06,h,.06,'#f4f1ea');for(const t of[.33,.66])box(0,y+h*t,.08,w,.05,.06,'#f4f1ea');
 if(ped){const t=y+h+.17;quad([-w/2-.25,t,.22],[w/2+.25,t,.22],[0,t+.42,.22],[0,t+.42,.22],trim);box(0,t,.12,w+.55,.07,.3,trim)}
 turn(s,a);shift(s,x,z)}
function balustrade(x0,z0,x1,z1,y){const L=Math.hypot(x1-x0,z1-z0),n=Math.floor(L/.38);for(let i=0;i<=n;i++){const t=i/n,x=x0+(x1-x0)*t,z=z0+(z1-z0)*t;
 if(i%10==0||i==n){box(x,y,z,.32,.85,.32,trim);lathe(x,y+.85,z,[[.08,0],[.17,.15],[.12,.28],[0,.36]],trim,0,8)}else lathe(x,y,z,[[.07,0],[.12,.2],[.05,.52],[.07,.68]],trim,0,7)}
 box((x0+x1)/2,y+.68,(z0+z1)/2,Math.abs(x1-x0)+.22,.13,Math.abs(z1-z0)+.22,trim)}
/* plinth */
box(0,0,0,23,.35,12.6,'#a9a49b');box(0,.35,0,22.4,.35,12,'#bdb7ac');
/* main block and wings */
function block(x,w,d,h){box(x,.7,0,w,h,d,stone,5);box(x,.7,0,w+.24,.5,d+.24,'#bcb3a2',5);box(x,4.35,0,w+.3,.25,d+.3,trim);
 box(x,.7+h,0,w+.25,.35,d+.25,trim);for(let u=-w/2+.2;u<w/2;u+=.4)for(const s of[-1,1])box(x+u,.88+h-.3,s*(d/2+.14),.18,.14,.16,trim);
 box(x,1.05+h,0,w+.8,.22,d+.8,trim);const y=1.27+h,a=x-w/2-.15,b=x+w/2+.15,e=d/2+.15;
 balustrade(a,e,b,e,y);balustrade(a,-e,b,-e,y);balustrade(a,-e,a,e,y);balustrade(b,-e,b,e,y)}
block(0,11,8,7.4);block(-8,5,7,6.6);block(8,5,7,6.6);
/* hip roof + dome */
{const y=8.8,b=[[-4.8,y,3.4],[4.8,y,3.4],[4.8,y,-3.4],[-4.8,y,-3.4]],t=[[-2.6,10.3,1.6],[2.6,10.3,1.6],[2.6,10.3,-1.6],[-2.6,10.3,-1.6]];
 for(let i=0;i<4;i++){const j=(i+1)%4;quad(b[i],b[j],t[j],t[i],roof,5)}quad(...t,roof)}
lathe(0,10.3,0,[[1.75,0],[1.75,1],[1.95,1.05],[1.95,1.2],[1.65,1.25]],trim,0,32);
{const p=[];for(let i=0;i<=10;i++){const t=i/10*1.45;p.push([1.65*Math.cos(t),1.25+1.9*Math.sin(t)])}lathe(0,10.3,0,p,'#6f8f86',3,32)}
lathe(0,13.3,0,[[.3,0],[.3,.45],[.42,.5],[.1,.75],[.05,1.5],[0,1.55]],'#d9ad4e',3,14);
for(let i=0;i<10;i++){const s=V.length;box(0,10.45,1.73,.34,.65,.08,'#ffd9a0',1);turn(s,i*.6283)}
/* windows */
for(const x of[-9.4,-8,-6.6,6.6,8,9.4])for(const[z,a]of[[3.5,0],[-3.5,Math.PI]]){win(x,z,a,1.7,.75,2,false);win(x,z,a,5,.75,1.7,true)}
for(const s of[-1,1])for(const z of[-2.1,0,2.1]){win(s*10.5,z,s*1.5708,1.7,.85,2,false);win(s*10.5,z,s*1.5708,5,.85,1.7,true)}
for(const x of[-4.4,-2.2,0,2.2,4.4]){win(x,-4,Math.PI,1.7,.95,2.1,false);win(x,-4,Math.PI,5.2,.95,2,true)}
for(const x of[-4.4,4.4]){win(x,4,0,1.7,.9,2.1,false);win(x,4,0,5.2,.9,2,true)}
for(const x of[-2.4,0,2.4])win(x,4,0,5.3,.9,1.9,true);
/* two big doors: four swinging leaves */
for(const x of[-1.45,1.45]){quad([x-.95,.7,4.02],[x+.95,.7,4.02],[x+.95,4.1,4.02],[x-.95,4.1,4.02],'#e8a860',6);
 for(const u of[-1.04,1.04])box(x+u,.7,4.1,.18,3.5,.24,trim);box(x,4.05,4.1,2.25,.18,.24,trim);box(x,4.2,4.2,2.5,.2,.35,trim);
 for(const h of[1,-1]){const st=V.length,cx=x-h*.475;box(cx,.72,4.13,.945,3.31,.1,'#5a3320',2);
  for(const[y,ht]of[[.95,.75],[1.9,1.05],[3.15,.65]]){box(cx,y,4.19,.68,ht,.05,'#7a4a2c',2);box(cx,y+.1,4.22,.46,ht-.2,.04,'#643a22',2)}
  lathe(x-h*.14,2.25,4.3,[[0,-.09],[.09,0],[0,.09]],'#f0c15a',3,10);for(let i=st;i<V.length;i+=12){V[i+10]=x-h*.95;V[i+11]=h}}}
/* portico */
box(0,.7,5,9.4,.08,2.4,'#cfc8bb');
for(const x of[-4.2,-2.9,-.0,2.9,4.2])if(x)column(x,.78,5.55,6.9,.34);
for(const x of[-4.2,4.2])column(x,.78,4.4,6.9,.3);
box(0,7.68,4.95,9.5,1.15,2.1,trim);box(0,8.83,5,10,.22,2.4,trim);
{const y=9.05,l=[-5,y,6.1],r=[5,y,6.1],t=[0,11.1,6.1],lb=[-5,y,3.4],rb=[5,y,3.4],tb=[0,11.1,3.4];quad(l,r,t,t,stone);quad(r,rb,tb,t,roof,5);quad(lb,l,t,tb,roof,5);
 for(const[p,q]of[[l,t],[t,r]]){const f=(v,dy,z)=>[v[0],v[1]+dy,z];quad(f(p,0,6.25),f(q,0,6.25),f(q,.24,6.25),f(p,.24,6.25),trim);quad(f(p,.24,6.25),f(q,.24,6.25),f(q,.24,6),f(p,.24,6),trim)}}
lathe(0,9.55,6.12,[[0,0],[.3,.12],[.36,.4],[.2,.65],[0,.7]],'#d9ad4e',3,16);
/* name boards: frieze front, back */
for(const[z,a,y,w]of[[6.02,0,7.78,8.8],[4.2,Math.PI,7.05,9]]){const s=V.length;quad([-w/2,y,z],[w/2,y,z],[w/2,y+.95,z],[-w/2,y+.95,z],'#ffffff',4,[[0,1],[1,1],[1,0],[0,0]]);turn(s,a)}
/* steps, lamps, topiary */
for(let i=0;i<4;i++)box(0,i*.175,7.55-i*.32,8.6-i*.2,.175,.9,'#cbc5b9');
for(const x of[-5.2,5.2]){box(x,.7,5.4,.6,.5,.6,trim);lathe(x,1.2,5.4,[[.09,0],[.06,1.7],[.16,1.75]],'#2b2d30',3,10);lathe(x,2.95,5.4,[[.14,0],[.26,.3],[.14,.55]],'#ffd27a',6,10);lathe(x,3.5,5.4,[[.22,0],[0,.25]],'#2b2d30',3,10)}
for(const x of[-9.4,-6.6,6.6,9.4,-3.55,3.55]){const z=Math.abs(x)<4?4.55:4.7,y=.7;lathe(x,y,z,[[.22,0],[.34,.5],[.38,.55],[0,.55]],'#b9a48a',0,12);lathe(x,y+.5,z,[[0,0],[.38,.2],[.3,.7],[0,1.5]],'#35523a',5,12)}
const N=V.length/12;
/* ---- 4BHK interior ---- */
const wall='#efe7da',gold='#d6a94f',wood='#6b4128',white='#f6f3ee';
function wl(x0,z0,x1,z1,c=wall){const w=Math.abs(x1-x0)+.18,d=Math.abs(z1-z0)+.18,x=(x0+x1)/2,z=(z0+z1)/2;box(x,0,z,w,3.2,d,c);box(x,0,z,w+.05,.16,d+.05,white);box(x,3.2,z,w+.04,.07,d+.04,gold,3)}
function floor(x0,z0,x1,z1,c,m){quad([x0,.02,z1],[x1,.02,z1],[x1,.02,z0],[x0,.02,z0],c,m)}
function obj(x,z,a,fn){const s=V.length;fn();turn(s,a);shift(s,x,z)}
function legs(w,d,h,c){for(const i of[-1,1])for(const j of[-1,1])box(i*w/2,0,j*d/2,.09,h,.09,c,3)}
function bed(x,z,col){obj(x,z,0,()=>{box(0,0,0,2.5,.35,2.9,wood,2);box(0,.35,0,2.35,.3,2.75,white);box(0,.6,.45,2.4,.13,1.85,col);box(0,.74,1,2.42,.05,.45,gold,3);
 box(0,0,-1.55,2.7,1.7,.22,col);for(let u=-1;u<=1;u+=.5)box(u,.75,-1.42,.04,.85,.04,gold,3);for(const u of[-.55,.55])box(u,.65,-1,.85,.22,.5,'#fffdf8');
 for(const u of[-1.7,1.7]){box(u,0,-1.25,.6,.6,.6,wood,2);lathe(u,.6,-1.25,[[.14,0],[.04,.1],[.04,.4]],gold,3,10);lathe(u,.98,-1.25,[[.27,0],[.17,.34],[0,.34]],'#ffd99a',6,14)}})}
function wardrobe(x,z,a){obj(x,z,a,()=>{box(0,0,0,2.4,2.6,.65,'#8a5a38',2);for(const u of[-.6,0,.6])box(u,.08,.34,.025,2.44,.02,'#3a2314');for(const u of[-.7,-.5,.5,.7])box(u,1.1,.36,.04,.45,.05,gold,3)})}
function art(x,y,z,a,c1,c2){obj(x,z,a,()=>{box(0,y,0,1.5,1,.07,gold,3);box(0,y+.08,.04,1.34,.84,.02,c1);lathe(.2,y+.5,.06,[[0,-.26],[.27,0],[0,.26]],c2,0,16);box(-.35,y+.2,.06,.3,.55,.03,white)})}
function plant(x,z){lathe(x,0,z,[[.2,0],[.34,.55],[0,.55]],gold,3,14);for(let i=0;i<7;i++){const t=i*.9;lathe(x+Math.cos(t)*.2,.55+i*.13,z+Math.sin(t)*.2,[[0,0],[.28,.16],[0,.5]],i%2?'#2f5b3a':'#3f7248',0,8)}}
function chand(x,z){lathe(x,2.75,z,[[.02,0],[.02,.65]],gold,3,6);lathe(x,2.75,z,[[.55,0],[.58,.05],[.5,.06]],gold,3,20);for(let i=0;i<10;i++){const t=i*.628;lathe(x+Math.cos(t)*.55,2.8,z+Math.sin(t)*.55,[[0,0],[.07,.09],[0,.24]],'#fff0c4',6,8);lathe(x+Math.cos(t)*.38,2.5,z+Math.sin(t)*.38,[[0,0],[.05,.1],[0,.2]],'#eaf4ff',3,6)}lathe(x,2.3,z,[[0,0],[.14,.18],[0,.36]],'#eaf4ff',3,10)}
function chair(x,z,a){obj(x,z,a,()=>{legs(.45,.45,.45,gold);box(0,.45,0,.6,.14,.6,'#e8dcc6');box(0,.55,-.28,.6,.85,.1,'#e8dcc6')})}
function sofa(x,z,a,w,c){obj(x,z,a,()=>{box(0,.12,0,w,.35,1.05,c);box(0,.47,-.42,w,.65,.26,c);for(const u of[-1,1])box(u*(w/2+.1),.12,0,.24,.66,1.08,c);const n=Math.round(w/.95);for(let i=0;i<n;i++){const u=-w/2+(i+.5)*w/n;box(u,.47,.08,w/n-.05,.17,.82,c);box(u,.66,-.22,w/n*.62,.42,.15,i%2?gold:white)}legs(w,.9,.12,gold)})}
/* floors and walls */
box(0,-.5,0,24.6,.49,16.6,'#cbbfa8');
floor(-12,-8,12,-1,'#a8754a',9);floor(-12,-1,12,8,'#e9e4da',8);floor(7,1,12,8,'#cfd8dc',8);
wl(-12,-8,12,-8);wl(-12,-8,-12,8);wl(12,-8,12,8);wl(-12,8,.2,8);wl(3.8,8,12,8);
for(const x of[-6,0,6])wl(x,-8,x,-1);
for(let i=0;i<4;i++){const x=-12+i*6;wl(x,-1,x+3.8,-1);wl(x+5.5,-1,x+6,-1)}
wl(-12,1,-9.8,1);wl(-7.8,1,-6,1);wl(7,1,8.6,1);wl(10.4,1,12,1);
wl(-6,1,-6,3);wl(-6,6,-6,8);wl(7,1,7,8);
for(const x of[-2])for(const z of[1.3,7.7]){column(x,0,z,3.2,.17)}
for(const x of[.2,3.8]){box(x,0,8,.3,3.2,.35,gold,3)}
/* tall windows on outer walls */
for(const x of[-9,-3,3,9])win(x,-7.9,0,1,1.5,1.5,false);
for(const x of[-9,-3.2,5.4,9.5])win(x,7.9,Math.PI,1,1.4,1.5,false);
/* bedrooms */
[['#7b2f45','#e8d3a2'],['#2e5173','#d9b9a0'],['#3d6b5a','#e6c7c0'],['#6d4a82','#cfd9c4']].forEach(([c,d],i)=>{const x=-9+i*6;floor(x-1.9,-6.2,x+1.9,-2.2,d,0);
 quad([x-1.9,.03,-2.2],[x+1.9,.03,-2.2],[x+1.9,.03,-6.2],[x-1.9,.03,-6.2],d);bed(x-.35,-6.2,c);wardrobe(x+2.55,-3.9,-1.5708);art(x-.35,2,-7.86,0,c,gold);chand(x,-4.2);plant(x-2.45,-1.7);box(x-.35,0,-3.9,1.7,.45,.55,c)});
/* living room */
quad([-.6,.035,6.4],[5.6,.035,6.4],[5.6,.035,2],[-.6,.035,2],'#8d2f3c');
sofa(2.4,6.1,Math.PI,3.4,'#e7ddcb');sofa(-.3,4,1.5708,2.1,'#1f4d57');sofa(5.2,4,-1.5708,2.1,'#1f4d57');
obj(2.4,4,0,()=>{legs(1.5,.8,.42,gold);box(0,.42,0,1.8,.09,1.05,'#2b2b30',3);lathe(.3,.51,0,[[.08,0],[.18,.15],[.07,.35],[.1,.42]],'#dfe9ee',3,14)});
obj(2.4,1.25,0,()=>{box(0,0,0,4,.5,.55,wood,2);box(0,.8,-.1,3,1.7,.1,'#0c0d10',3);box(0,.9,-.03,2.8,1.5,.02,'#14171f',3);for(const u of[-1.75,1.75])lathe(u,.5,0,[[.15,0],[.22,.4],[.07,.75],[.12,.85]],gold,3,14)});
wl(.2,1,4.6,1,'#4a3a33');chand(2.4,4);plant(-1.2,7.3);plant(6.4,7.3);plant(6.4,1.8);art(6.87,1.8,4,-1.5708,'#1f4d57','#e8b34f');
/* dining with birthday cake */
obj(-4,4.5,0,()=>{legs(1.2,2.6,.75,gold);box(0,.75,0,1.6,.1,3.1,'#3b2417',2);
 for(const v of[-1.15,1.15])for(const u of[-.45,.45])lathe(u,.85,v,[[.2,0],[.23,.03],[0,.03]],white,0,16)});
for(const z of[3.5,4.5,5.5]){chair(-5.1,z,1.5708);chair(-2.9,z,-1.5708)}chair(-4,2.5,0);chand(-4,4.5);art(-4,1.8,7.87,Math.PI,'#7b2f45',gold);
/* kitchen */
function counter(x,z,w,d){box(x,0,z,w,.9,d,'#24404a');box(x,.9,z,w+.08,.09,d+.08,'#efeeea',8)}
counter(-11.45,4.9,.85,5.4);counter(-9.6,7.45,2.8,.85);counter(-8.9,4.4,1.2,2.4);
for(let z=2.6;z<7.2;z+=.85){box(-11,.4,z,.05,.05,.4,gold,3);box(-11.65,1.9,z,.45,.9,.8,'#e9e2d3',2)}
box(-11.45,1,4.4,.7,.03,1,'#101012',3);for(const z of[4.15,4.65])lathe(-11.45,1.03,z,[[.16,0],[.15,.02],[0,.02]],'#e2572b',6,16);box(-11.5,1.9,4.4,.6,.35,1.15,'#b9bec2',3);
box(-6.65,0,7.44,.95,2.3,.86,'#c9ced2',3);box(-6.65,.1,6.99,.85,2.1,.04,'#f2f8ff',6);for(const y of[.6,1.15,1.7]){box(-6.65,y,6.96,.84,.03,.05,'#9aa4ad',3);for(const[u,c]of[[-.25,'#e2572b'],[0,'#7fb86a'],[.25,'#f3d27a']])box(-6.65+u,y+.03,6.96,.14,.28,.04,c)}
for(const z of[3.7,4.4,5.1]){lathe(-7.8,0,z,[[.2,0],[.04,.05],[.04,.7],[.24,.72],[.22,.84],[0,.84]],gold,3,14);lathe(-8.9,2.35,z,[[.22,0],[.05,.2],[.01,.22],[.01,.85]],gold,3,14);lathe(-8.9,2.33,z,[[0,0],[.1,.03],[0,.06]],'#ffe3a8',6,10)}
for(const[z,c]of[[3.8,'#e8862e'],[4.1,'#c8323c'],[5,'#d9c13a']])lathe(-8.9,.99,z,[[0,0],[.11,.1],[0,.21]],c,0,10);
/* spa bathroom */
obj(10.6,5.4,0,()=>{box(0,0,0,1.7,.7,3,white,8);box(0,.7,0,1.35,.02,2.65,'#6fc3d8',3);lathe(-.65,.7,-1.3,[[.04,0],[.04,.35]],gold,3,8)});
counter(7.55,4.5,.65,2.8);for(const z of[3.8,5.2]){lathe(7.55,.99,z,[[.15,0],[.28,.15],[.24,.14]],white,8,18);box(7.15,1.35,z,.07,1.2,.85,gold,3);box(7.2,1.42,z,.02,1.06,.72,'#bfd6e2',3)}
box(9,0,7.35,.55,.42,.75,white,8);box(9,.42,7.65,.6,.6,.25,white,8);plant(11.4,1.7);plant(7.6,7.4);chand(9.4,4.4);
/* gallery hallway */
quad([-11.5,.035,.45],[11.5,.035,.45],[11.5,.035,-.45],[-11.5,.035,-.45],'#8d2f3c');for(const x of[-11.5,11.5])plant(x,0);
/* lived-in details */
for(const[x,z,a]of[[-9,-7.78,0],[-3,-7.78,0],[3,-7.78,0],[9,-7.78,0],[-9,7.78,3.1416],[-3.2,7.78,3.1416],[5.4,7.78,3.1416]])obj(x,z,a,()=>{box(0,2.72,.06,2.5,.06,.06,gold,3);for(const s of[-1,1])for(let i=0;i<4;i++)box(s*(.88+i*.11),.12,.07+(i%2)*.05,.12,2.62,.07,x<0?'#b9677a':'#6f8f9c')});
obj(-5.82,-5.8,1.5708,()=>{for(let y=.2;y<2.2;y+=.5){box(0,y,0,1.5,.05,.34,wood,2);for(let i=0;i<9;i++)box(-.62+i*.14,y+.05,0,.1,.25+(i*7%4)*.04,.24,['#a8434d','#37607a','#d2a84a','#4d7a58'][(i+y*3|0)%4])}for(const u of[-.77,.77])box(u,0,0,.05,2.3,.36,wood,2)});
for(const[x,y,c]of[[-5.88,1.9,'#e9b7a0'],[-5.88,1.35,'#9fc0d4'],[-5.88,2.45,'#c7d8a8']])obj(x,2,1.5708,()=>{box(0,y,0,.5,.42,.04,wood,2);box(0,y+.05,.03,.4,.32,.01,c)});
lathe(-7.2,0,-.55,[[.18,0],[.24,.35],[0,.35]],'#7a5b46',0,12);
const NH=V.length/12;
/* ceiling, shown only inside rooms */
quad([-12,3.3,-8],[12,3.3,-8],[12,3.3,8],[-12,3.3,8],'#f4efe6',10);
const NC=V.length/12;
/* outdoor floor */
const F=V.length/12;quad([-90,0,90],[90,0,90],[90,0,-90],[-90,0,-90],'#8a9098',7);
/* ===== movable models ===== */
function part(f){const s=V.length/12;f();return[s,V.length/12-s]}
function ball(x,y,z,a,b,c,col,m=11,n=14){const P=(i,j)=>{const t=i/n*6.2832,u=j/n*3.1416-1.5708,d=[Math.cos(u)*Math.cos(t),Math.sin(u),-Math.cos(u)*Math.sin(t)];return[[x+d[0]*a,y+d[1]*b,z+d[2]*c],norm([d[0]/a,d[1]/b,d[2]/c])]};
 for(let i=0;i<n;i++)for(let j=0;j<n;j++){const p=P(i,j),q=P(i+1,j),r=P(i+1,j+1),s=P(i,j+1);tri([p[0],q[0],r[0]],[p[1],q[1],r[1]],col,m);tri([p[0],r[0],s[0]],[p[1],r[1],s[1]],col,m)}}
function rod(a,b,r0,r1,col,m=11,s=10){const d=norm(sub(b,a)),u=norm(cross(d,Math.abs(d[1])<.9?[0,1,0]:[1,0,0])),v=cross(d,u),R=k=>u.map((q,i)=>q*Math.cos(k/s*6.2832)+v[i]*Math.sin(k/s*6.2832));
 for(let k=0;k<s;k++){const n=R(k),o=R(k+1),P=(c,n,r)=>c.map((q,i)=>q+n[i]*r),A=P(a,n,r0),B=P(a,o,r0),C=P(b,o,r1),D=P(b,n,r1);tri([A,B,C],[n,o,o],col,m);tri([A,C,D],[n,o,n],col,m)}}
function human(o){const{suit,pants,skin,hair}=o;
 const legs=[-1,1].map(s=>part(()=>{rod([s*.13,.98,0],[s*.14,.52,0],.12,.09,pants);rod([s*.14,.52,0],[s*.14,.08,0],.09,.07,pants);ball(s*.14,.06,.07,.09,.065,.17,'#0b0b0d',3)}));
 const sit=part(()=>{for(const s of[-1,1]){rod([s*.13,.62,0],[s*.15,.62,.46],.12,.095,pants);ball(s*.15,.62,.46,.095,.095,.095,pants);rod([s*.15,.62,.46],[s*.15,.08,.5],.09,.07,pants);ball(s*.15,.06,.57,.09,.065,.17,'#0b0b0d',3)}});
 const torso=part(()=>{const w=o.w;ball(0,1.0,0,.22*w,.15,.15,pants);rod([0,.98,0],[0,1.25,0],.19*w,.2*w,suit,11,18);rod([0,1.25,0],[0,1.46,0],.2*w,.27*w,suit,11,18);ball(0,1.46,0,.31*w,.11,.17,suit);rod([0,1.48,0],[0,1.65,0],.075,.068,skin);
  if(o.man){quad([-.075,1.55,.19],[0,1.12,.215],[0,1.12,.215],[.075,1.55,.19],'#08080a',11);for(const s of[-1,1]){rod([s*.085,1.55,.17],[s*.015,1.14,.222],.028,.008,'#222228')}for(const y of[1.2,1.29,1.37])ball(0,y,.223,.013,.013,.008,'#555560',3,8);
   rod([-.04,1.53,.185],[0,1.43,.222],.005,.005,'#d8dbe0',3,5);rod([0,1.43,.222],[.04,1.53,.185],.005,.005,'#d8dbe0',3,5);rod([0,1.0,0],[0,1.06,0],.2,.2,'#050506',3,18);box(0,1.003,.2,.09,.055,.025,'#c9ccd1',3)}
  else{rod([0,.6,0],[0,1.05,0],.36,.19,suit,11,20);rod([0,1.04,0],[0,1.08,0],.2,.2,'#f3d27a',3,18)}});
 const head=part(()=>{ball(0,1.8,0,.135,.17,.14,skin,11,20);for(const s of[-1,1]){ball(s*.135,1.8,0,.022,.04,.025,skin);ball(s*.048,1.82,.128,.027,.015,.012,'#f4eee8');ball(s*.046,1.82,.139,.011,.012,.006,'#2a1a10',3,8);rod([s*.015,1.848+(o.man?-.006:.005),.138],[s*.095,1.862+(o.man?.008:0),.122],.008,.006,'#23150d')}
  if(o.man){ball(0,1.735,.02,.138,.095,.138,'#141417',0,20);ball(0,1.78,.135,.025,.035,.022,'#17171a');rod([0,1.57,0],[0,1.72,.01],.1,.13,'#121215',0,18);for(const y of[1.61,1.65,1.69])rod([0,y,.008],[0,y+.012,.008],.119+(y-1.61)*.2,.119+(y-1.61)*.2,'#1b1b20',11,18);
   ball(0,1.915,-.02,.152,.085,.155,hair,2,18);ball(0,1.82,-.065,.15,.15,.1,hair,2);for(const s of[-1,1]){ball(s*.115,1.88,-.01,.05,.11,.11,hair,2);rod([s*.01,1.985,.06],[s*.105,1.935,.13],.042,.03,hair,2);rod([s*.105,1.935,.13],[s*.15,1.82,.095],.03,.006,hair,2);rod([s*.04,1.975,.09],[s*.082,1.875,.15],.022,.003,hair,2);rod([s*.03,1.99,-.01],[s*.17,1.89,.02],.035,.008,hair,2)}}
  else{ball(0,1.775,.14,.017,.025,.018,skin);for(const s of[-1,1]){ball(s*.078,1.765,.108,.027,.017,.012,'#e59a8a');ball(s*.12,1.76,-.02,.055,.2,.09,hair,2);rod([s*.13,1.72,-.02],[s*.19,1.4,.05],.055,.012,hair,2);ball(s*.137,1.765,.015,.012,.012,.012,'#f3d27a',3,8)}
   ball(0,1.9,-.02,.15,.095,.155,hair,2,18);ball(0,1.77,-.075,.15,.21,.095,hair,2);rod([-.02,1.955,.09],[.12,1.88,.115],.032,.012,hair,2)}});
 const mouth=o.man?null:part(()=>ball(0,1.718,.128,.038,.011,.012,'#b8485a'));
 const arm=[-1,1].map(s=>part(()=>{const w=o.w;ball(s*.3*w,1.45,0,.1*w,.1,.1,suit);rod([s*.31*w,1.45,0],[s*.38*w,1.17,0],.095*w,.072*w,suit);ball(s*.38*w,1.17,0,.072*w,.072*w,.072*w,suit);rod([s*.38*w,1.17,0],[s*.39*w,.9,.04],.07*w,.045,o.man?suit:skin);ball(s*.39*w,.83,.05,.045,.068,.032,skin);
  if(o.man&&s>0)rod([s*.389*w,.915,.038],[s*.39*w,.88,.044],.058,.056,'#0a0a0c',3);if(o.man&&s>0)ball(s*.39*w+.055,.898,.04,.018,.038,.038,'#aab0b8',3,10)}));
 return{legs,sit,torso,head,mouth,arm}}
const HIM=human({man:1,w:1.12,suit:'#1b1b20',pants:'#151519',skin:'#bd8a69',hair:'#38261a'}),KID=human({w:.82,suit:'#8f6cc4',pants:'#c68f70',skin:'#cb9776',hair:'#1f140f'});
const blob=(x,y,z,r,c,m)=>ball(x,y,z,r,r*.6,r,c,m,8);
const SMEAR=part(()=>{for(const[x,y,z,r]of[[.04,1.78,.15,.05],[-.06,1.74,.14,.045],[.07,1.72,.14,.035],[-.02,1.9,.16,.032],[.09,1.83,.12,.028],[-.09,1.81,.11,.025]])ball(x,y,z,r,r*.75,.025,'#fbd0dc',11,9)});
const CREAM=part(()=>{for(let i=0;i<6;i++)blob(Math.cos(i)*.06,Math.sin(i*2)*.05,Math.sin(i)*.06,.07,'#fbd0dc',11)});
function sector(a0,a1,r,y0,y1,c){const n=Math.max(4,(a1-a0)*8|0),P=(t,y,q=r)=>[q*Math.cos(t),y,-q*Math.sin(t)];for(let i=0;i<n;i++){const t=a0+(a1-a0)*i/n,u=a0+(a1-a0)*(i+1)/n,nt=[Math.cos(t),0,-Math.sin(t)],nu=[Math.cos(u),0,-Math.sin(u)];
 tri([P(t,y0),P(u,y0),P(u,y1)],[nt,nu,nu],c,11);tri([P(t,y0),P(u,y1),P(t,y1)],[nt,nu,nt],c,11);tri([P(0,y1,0),P(t,y1),P(u,y1)],[[0,1,0]],'#fff3ec',11);ball(...P((t+u)/2,y1+.012,r-.03),.028,.025,.028,'#fff8f2',11,6)}
 if(a1-a0<6)for(const t of[a0,a1])for(const[h0,h1,col]of[[0,.4,'#6a3a22'],[.4,.55,'#f7c3d1'],[.55,1,'#6a3a22']]){const A=y0+(y1-y0)*h0,B=y0+(y1-y0)*h1;quad(P(0,A,0),P(t,A),P(t,B),P(0,B,0),col,11)}}
const W0=4.19,W1=5.23;
const CAKE=part(()=>{lathe(0,0,0,[[.12,0],[.08,.03],[.5,.05],[.5,.07],[0,.07]],'#d6a94f',3,28);sector(W1,W0+6.2832,.4,.07,.33,'#f29db8');sector(0,6.2832,.24,.33,.52,'#fbe3d3')});
const WEDGE=part(()=>sector(W0,W1,.4,.07,.33,'#f29db8'));
const spots=[...Array(7)].map((_,i)=>[Math.cos(i*.9)*.15,Math.sin(i*.9)*.15]);
const CANDLES=part(()=>spots.forEach(([x,z],i)=>rod([x,.52,z],[x,.7,z],.016,.016,i%2?'#7fc7e8':'#f3d27a')));
const FLAMES=part(()=>spots.forEach(([x,z])=>{ball(x,.75,z,.022,.048,.022,'#ffb22e',6,8);ball(x,.737,z,.011,.024,.011,'#fff0b0',6,6)}));
const KNIFE=part(()=>{box(0,0,0,.05,.012,.34,'#dfe4ea',3);box(0,-.008,.26,.065,.04,.2,'#2a170e',2)});
const BOWL=part(()=>{lathe(0,0,0,[[.11,0],[.24,.16],[.26,.18],[.235,.18],[.1,.025],[0,.025]],'#e9edf0',3,24)});
const FLOUR=part(()=>ball(0,.07,0,.17,.075,.17,'#f6f0e2'));
const EGGS=part(()=>{for(const x of[-.06,.07]){ball(x,.145,x*.5,.062,.02,.055,'#ffffff');ball(x,.16,x*.5,.027,.022,.027,'#ffb21e')}});
const LUMPS=part(()=>{ball(0,.075,0,.175,.07,.175,'#b98a63');for(let i=0;i<5;i++)ball(Math.cos(i*1.3)*.09,.14,Math.sin(i*1.3)*.09,.04,.015,.03,i%2?'#4a2514':'#f0e4cf')});
const BATTER=part(()=>{ball(0,.08,0,.19,.068,.19,'#5d301b');for(let i=0;i<9;i++)ball(Math.cos(i*.55)*(.03+i*.013),.15-i*.002,Math.sin(i*.55)*(.03+i*.013),.025,.01,.025,'#7c472c')});
const WHISK=part(()=>{rod([0,.2,0],[.12,.52,.12],.018,.022,'#c8ced6',3);for(let i=0;i<6;i++){const x=Math.cos(i*1.05)*.07,z=Math.sin(i*1.05)*.07;rod([0,.22,0],[x,.14,z],.004,.004,'#d9dee4',3,5);rod([x,.14,z],[0,.09,0],.004,.004,'#d9dee4',3,5)}});
const TVON=part(()=>{box(2.4,.9,1.26,2.8,1.5,.012,'#3aa0d8',6);ball(3.2,1.95,1.27,.22,.22,.01,'#ffd35c',6);ball(1.9,.98,1.27,1,.55,.012,'#3f9b62',6);ball(3.1,.95,1.275,.8,.38,.012,'#2f7a50',6)});
const FRIDGE=part(()=>{box(-6.65,0,6.9,.95,2.3,.07,'#c9ced2',3);box(-6.99,.9,6.84,.05,1,.06,'#555a60',3);ball(-6.5,1.7,6.855,.06,.06,.015,'#e2572b');ball(-6.35,1.45,6.855,.05,.05,.015,'#8f6cc4')});
const BUBBLES=part(()=>{for(let i=0;i<60;i++){const x=10.6+Math.sin(i*7.3)*.58,z=5.4+Math.cos(i*3.7)*1.2,r=.06+(i%5)*.02;ball(x,.74+(i%3)*.03,z,r,r,r,'#f6fbff',11,7)}});
/* GL */
const mk=(t,s)=>{const o=gl.createShader(t);gl.shaderSource(o,s);gl.compileShader(o);if(!gl.getShaderParameter(o,gl.COMPILE_STATUS))console.error(gl.getShaderInfoLog(o));return o};
const prog=(v,f)=>{const p=gl.createProgram();gl.attachShader(p,mk(35633,'#version 300 es\n'+v));gl.attachShader(p,mk(35632,'#version 300 es\nprecision highp float;precision highp sampler2DShadow;\n'+f));['P','Nn','C','M','T'].forEach((n,i)=>gl.bindAttribLocation(p,i,n));gl.linkProgram(p);return p};
const VS=`in vec3 P,Nn,C;in float M;in vec2 T;uniform mat4 vp,lm;uniform float flip;out vec3 p,n,c;out float m;out vec2 t;out vec4 l;
uniform float open;uniform mat4 mdl;void main(){vec3 q=(mdl*vec4(P,1)).xyz,N=mat3(mdl)*Nn;if(M!=4.&&T.y!=0.){float a=open*1.75,s=sin(a)*T.y,k=cos(a);vec2 r=vec2(P.x-T.x,P.z-4.13);q.x=T.x+r.x*k-r.y*s;q.y=P.y;q.z=4.13+r.x*s+r.y*k;N=vec3(Nn.x*k-Nn.z*s,Nn.y,Nn.x*s+Nn.z*k);}p=q;n=N;c=C;m=M;t=T;l=lm*vec4(q,1);gl_Position=vp*vec4(q.x,q.y*flip,q.z,1);}`;
const main=prog(VS,`in vec3 p,n,c;in float m;in vec2 t;in vec4 l;uniform vec3 eye,sun;uniform sampler2DShadow sm;uniform sampler2D tx;uniform float flip,ins,eve;out vec4 o;
float h(vec3 q){return fract(sin(dot(q,vec3(12.9,78.2,37.7)))*43758.5);}
float noise(vec3 q){vec3 i=floor(q),f=fract(q);f=f*f*(3.-2.*f);float a=mix(mix(h(i),h(i+vec3(1,0,0)),f.x),mix(h(i+vec3(0,1,0)),h(i+vec3(1,1,0)),f.x),f.y);float b=mix(mix(h(i+vec3(0,0,1)),h(i+vec3(1,0,1)),f.x),mix(h(i+vec3(0,1,1)),h(i+vec3(1)),f.x),f.y);return mix(a,b,f.z);}
float shadow(){vec3 s=l.xyz/l.w*.5+.5;if(s.x<0.||s.x>1.||s.y<0.||s.y>1.)return 1.;float a=0.;for(int x=-2;x<=2;x++)for(int y=-2;y<=2;y++)a+=texture(sm,vec3(s.xy+vec2(x,y)/2048.,s.z-.0018));return a/25.;}
void main(){vec3 N=normalize(n),V=normalize(eye-p);if(m!=7.&&dot(N,V*vec3(1,flip,1))<0.)N=-N;int k=int(m+.5);
float sh=shadow(),d=max(dot(N,sun),0.)*sh;vec3 base=pow(c,vec3(2.2)),R=reflect(-V,N);
if(k==7){vec2 g=p.xz/3.;vec2 e=abs(fract(g)-.5);float seam=smoothstep(.485,.498,max(e.x,e.y));float r=length(p.xz);
float fr=pow(1.-max(V.y,0.),3.);vec3 col=vec3(.2,.23,.26)*(.55+.45*sh)+seam*.45+fr*.25;
col+=pow(max(dot(reflect(-V,vec3(0,1,0)),sun),0.),200.)*sh;float a=clamp(.62-fr*.2+seam*.25,0.,1.);
float fade=smoothstep(25.,75.,r);col=mix(col,vec3(.27,.28,.3),fade);a=mix(a,1.,fade);o=vec4(pow(col,vec3(1./2.2)),a);return;}
if(k==0||k==5){base*=.88+.2*noise(p*5.)+.08*noise(p*23.)-.04;base*=1.-.12*noise(vec3(p.x*3.,p.y*.5,p.z*3.));}
if(k==5&&abs(N.y)<.8){float row=floor(p.y/.36);float u=(abs(N.x)>.5?p.z:p.x)+mod(row,2.)*.45;base*=1.-.28*max(step(fract(p.y/.36),.07),step(fract(u/.9),.025));base*=.92+.14*h(vec3(floor(u/.9),row,1));}
if(k==2)base*=.75+.5*noise(vec3(p.x*30.,p.y*2.,p.z*30.));
vec3 amb=mix(vec3(.2,.19,.18),vec3(.42,.46,.54),N.y*.5+.5)*mix(.6,1.,smoothstep(0.,2.5,p.y));
if(k==8){float v=noise(p*1.7+noise(p*3.)*2.);base*=.93+.1*noise(p*6.)-.22*smoothstep(.05,0.,abs(v-.5));vec2 e=abs(fract(p.xz/1.5)-.5);base*=1.-.25*step(.493,max(e.x,e.y));}
if(k==9){float pl=floor(p.z/.28);base*=.75+.35*h(vec3(pl,floor(p.x/1.8+pl*.37),2))+.15*noise(vec3(p.x*2.,0,p.z*40.));}
if(ins>.5){amb=mix(vec3(.4,.34,.28),vec3(.62,.57,.5),N.y*.5+.5)*mix(.72,1.,smoothstep(0.,1.2,p.y));amb+=max(dot(N,normalize(vec3(-.5,.2,-.4))),0.)*.18;d*=.52;amb*=.92;}
if(ins>.5&&eve>.5){amb*=vec3(.42,.36,.42);d*=.12;amb+=vec3(.28,.16,.06)*smoothstep(.2,2.6,p.y);}
vec3 col=base*(amb+vec3(1.45,1.32,1.12)*d);
if(k==8||k==9)col+=pow(max(dot(R,normalize(vec3(.2,.7,-.5))),0.),60.)*.35;
if(k==10)col=base*.9;
if(k==1&&ins>.5)col=vec3(.55,.72,.95)*(.8+.4*p.y/3.);
else if(k==1){vec3 sky=mix(vec3(.12,.12,.13),vec3(.5,.56,.65),smoothstep(-.2,.6,R.y));float lit=step(.38,h(floor(p*vec3(.9,.35,.9))));
col=mix(vec3(.025,.035,.05),base*(.55+.5*noise(p*2.5)),lit*.85)+sky*(.12+.6*pow(1.-abs(dot(N,V)),3.))+pow(max(dot(R,sun),0.),90.)*sh*2.;}
if(k==3)col+=(pow(max(dot(R,sun),0.),30.)*sh*1.6+max(R.y,0.)*.25)*base*2.;
if(k==2)col+=pow(max(dot(R,sun),0.),25.)*sh*.15;
if(k==4){vec4 x=texture(tx,t);col=pow(x.rgb,vec3(2.2))*(.8+.5*d);}
if(k==6)col=base*2.4;
col=col*.88;col=col/(col+.85)*1.65;o=vec4(pow(col,vec3(1./2.2)),1);}`);
const depth=prog(VS,'out vec4 o;void main(){o=vec4(1);}');
const bg=prog('void main(){vec2 q=vec2((gl_VertexID<<1)&2,gl_VertexID&2);gl_Position=vec4(q*2.-1.,.999,1);}','uniform vec2 res;out vec4 o;void main(){vec2 q=gl_FragCoord.xy/res;vec3 c=mix(vec3(.46,.47,.49),vec3(.36,.38,.41),smoothstep(.35,1.,q.y));c+=.2*exp(-4.*length((q-vec2(.5,.45))*vec2(1.,1.4)));o=vec4(c,1);}');
const vao=gl.createVertexArray();gl.bindVertexArray(vao);gl.bindBuffer(34962,gl.createBuffer());gl.bufferData(34962,new Float32Array(V),35044);
[[3,0],[3,3],[3,6],[1,9],[2,10]].forEach(([s,o],i)=>{gl.enableVertexAttribArray(i);gl.vertexAttribPointer(i,s,5126,false,48,o*4)});
const tc=document.createElement('canvas');tc.width=2048;tc.height=224;const x=tc.getContext('2d');x.fillStyle='#2a2320';x.fillRect(0,0,2048,224);x.strokeStyle='#e2b659';x.lineWidth=10;x.strokeRect(14,14,2020,196);
x.fillStyle='#ffdc8a';x.textAlign='center';x.textBaseline='middle';x.font='bold 118px Georgia,serif';x.fillText('HAPPY BIRTHDAY ANJALI',1024,118,1920);
gl.activeTexture(gl.TEXTURE1);gl.bindTexture(3553,gl.createTexture());gl.texImage2D(3553,0,6408,6408,5121,tc);gl.generateMipmap(3553);
const S=2048,sun=norm([.45,.7,.6]),sun2=norm([.25,.9,.35]),O=[1/18,0,0,0,0,1/18,0,0,0,0,-1/50,0,0,0,-1.6,1];
const light=d=>mul(O,look(d.map((v,i)=>v*50+[0,3,0][i]),[0,3,0]));
function shadowMap(lm,first,count){const st=gl.createTexture();gl.activeTexture(gl.TEXTURE0);gl.bindTexture(3553,st);gl.texImage2D(3553,0,33190,S,S,0,6402,5125,null);
 for(const[k,v]of[[10241,9729],[10240,9729],[10242,33071],[10243,33071],[34892,34894]])gl.texParameteri(3553,k,v);
 const fb=gl.createFramebuffer();gl.bindFramebuffer(36160,fb);gl.framebufferTexture2D(36160,36096,3553,st,0);gl.bindTexture(3553,null);
 gl.enable(2929);gl.viewport(0,0,S,S);gl.clear(256);pass(depth,lm,1);gl.drawArrays(4,first,count);gl.bindFramebuffer(36160,null);return st}
const U=(p,n)=>gl.getUniformLocation(p,n);
function pass(p,vp,flip,lm=vp,open=0,ins=0){gl.useProgram(p);gl.uniformMatrix4fv(U(p,'vp'),false,vp);gl.uniformMatrix4fv(U(p,'lm'),false,lm);gl.uniform1f(U(p,'flip'),flip);gl.uniform1f(U(p,'open'),open);gl.uniform1f(U(p,'ins'),ins);gl.uniformMatrix4fv(U(p,'mdl'),false,[1,0,0,0,0,1,0,0,0,0,1,0,0,0,0,1])}
const mul=(a,b)=>{const r=Array(16).fill(0);for(let i=0;i<4;i++)for(let j=0;j<4;j++)for(let k=0;k<4;k++)r[j*4+i]+=a[k*4+i]*b[j*4+k];return r};
function look(e,t){const z=norm(sub(e,t)),X=norm(cross([0,1,0],z)),y=cross(z,X),d=v=>-v.reduce((s,q,i)=>s+q*e[i],0);return[X[0],y[0],z[0],0,X[1],y[1],z[1],0,X[2],y[2],z[2],0,d(X),d(y),d(z),1]}
const lm=light(sun),lm2=light(sun2),sOut=shadowMap(lm,0,N),sIn=shadowMap(lm2,N,NH-N);
/* sound, all synthesised */
let ac,out,muted=false;
function audio(){if(!ac){ac=new(window.AudioContext||window.webkitAudioContext)();out=ac.createGain();out.connect(ac.destination)}ac.resume();out.gain.value=muted?0:.8}
function note(f,at,len,vol,type='sine',to){const t=ac.currentTime+at,o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.setValueAtTime(f,t);if(to)o.frequency.exponentialRampToValueAtTime(to,t+len);g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(vol,t+.015);g.gain.exponentialRampToValueAtTime(.0001,t+len);o.connect(g);g.connect(out);o.start(t);o.stop(t+len+.05)}
function creak(at){const t=ac.currentTime+at,o=ac.createOscillator(),f=ac.createBiquadFilter(),g=ac.createGain();o.type='sawtooth';for(let i=0;i<40;i++)o.frequency.setValueAtTime(48+i*1.4+Math.random()*34,t+i*.045);f.type='bandpass';f.frequency.setValueAtTime(500,t);f.frequency.linearRampToValueAtTime(1100,t+1.8);f.Q.value=7;g.gain.setValueAtTime(.0001,t);g.gain.linearRampToValueAtTime(.5,t+.2);g.gain.linearRampToValueAtTime(.0001,t+1.85);o.connect(f);f.connect(g);g.connect(out);o.start(t);o.stop(t+1.9)}
function doorSound(){audio();note(900,0,.07,.3,'square',200);note(110,.05,.25,.5,'sine',45);creak(.2);note(85,2,.45,.6,'sine',35);[523,659,784,1047,1319].forEach((f,i)=>{note(f,2.1+i*.13,1.4,.16);note(f*2.01,2.1+i*.13,.6,.04)});song(3.6)}
function song(at){const G=392,A=440,B=494,C=523,D=587,E=659,F=698,H=784;let t=at;for(const[f,l]of[[G,.75],[G,.25],[A,1],[G,1],[C,1],[B,2],[G,.75],[G,.25],[A,1],[G,1],[D,1],[C,2],[G,.75],[G,.25],[H,1],[E,1],[C,1],[B,1],[A,2],[F,.75],[F,.25],[E,1],[C,1],[D,1],[C,2.5]]){note(f,t,l*.5+.35,.14,'triangle');note(f*2,t,l*.3+.2,.025);t+=l*.46}}
/* state */
const $=i=>document.getElementById(i);
const ROOMS=[['Whole home'],['Living room',[6.3,2.05,7.2],[.8,.9,2.8]],['Dining',[-2.4,2.2,7.3],[-4.6,.9,3.6]],['Kitchen',[-6.5,2.2,1.7],[-10.2,.9,5.6]],['Master bedroom',[-7.7,2.2,-1.35],[-9.9,.8,-6]],['Bedroom 2',[-1.7,2.2,-1.35],[-3.9,.8,-6]],['Bedroom 3',[4.3,2.2,-1.35],[2.1,.8,-6]],['Bedroom 4',[10.3,2.2,-1.35],[8.1,.8,-6]],['Spa bath',[11.5,2.3,1.5],[8.6,.7,5.6]]];
let yaw=.5,pit=.2,zoom=1,vel=0,auto=!matchMedia('(prefers-reduced-motion: reduce)').matches,idle=0,moved=0,pinch=0,last=0,mode='out',t0=0,yaw0=0,pit0=0,zoom0=1,room=0,hy=0,hp=.85,lx=0,ly=0;const pts=new Map();
const clamp=(v,a,b)=>Math.max(a,Math.min(b,v)),ease=t=>{t=clamp(t,0,1);return t*t*(3-2*t)};
function go(i){if(story)stopStory();room=i;zoom=1;lx=ly=0;hy=0;hp=.85;vel=0;[...$('bar').querySelectorAll('button:not(.go)')].forEach((b,j)=>b.setAttribute('aria-pressed',j==i));$('hint').textContent=i?'Drag to look around · pinch to zoom':'Pick a room · drag to turn the home'}
ROOMS.forEach(([n],i)=>{const b=document.createElement('button');b.textContent=n;b.onclick=()=>go(i);$('bar').append(b)});
const pb=document.createElement('button');pb.textContent='🎂 Start the party';pb.className='go';pb.onclick=()=>party();$('bar').prepend(pb);
const ex=document.createElement('button');ex.textContent='Go outside';ex.onclick=()=>{mode='out';zoom=1;yaw=.5;pit=.2;$('bar').hidden=true;$('title').hidden=false;$('hint').textContent='Tap to open the doors · drag to turn'};$('bar').append(ex);
$('snd').onclick=()=>{muted=!muted;if(muted&&window.speechSynthesis)speechSynthesis.cancel();if(out)out.gain.value=muted?0:.8;$('snd').textContent=muted?'Sound off':'Sound on'};
function enter(){if(mode!='out')return;doorSound();mode='opening';t0=performance.now();yaw0=Math.atan2(Math.sin(yaw),Math.cos(yaw));pit0=pit;zoom0=zoom;vel=0;$('hint').textContent='Welcome home, Anjali'}
cv.onpointerdown=e=>{cv.setPointerCapture(e.pointerId);pts.set(e.pointerId,[e.clientX,e.clientY]);if(pts.size==1)moved=0;else moved=99;vel=0;pinch=0};
function drag(dx,dy){if(mode=='opening')return;if(story){if(act&&act.swipe)act.add(Math.hypot(dx,dy));return}if(mode=='in'&&room){lx+=dx*.005;ly=clamp(ly+dy*.004,-.6,.6)}else if(mode=='in'){hy-=dx*.008;hp=clamp(hp+dy*.004,.35,1.45)}else{yaw-=dx*.008;pit=clamp(pit+dy*.004,.05,.8);vel=-dx*.008}}
cv.onpointermove=e=>{const q=pts.get(e.pointerId);if(!q)return;const dx=e.clientX-q[0],dy=e.clientY-q[1];pts.set(e.pointerId,[e.clientX,e.clientY]);moved+=Math.abs(dx)+Math.abs(dy);
 if(pts.size==2){const[a,b]=[...pts.values()],d=Math.hypot(a[0]-b[0],a[1]-b[1]);if(pinch&&mode!='opening')zoom=clamp(zoom*pinch/d,.5,1.5);pinch=d}else{drag(dx,dy);idle=performance.now()}};
cv.onpointerup=cv.onpointercancel=e=>{pts.delete(e.pointerId);pinch=0;idle=performance.now();if(e.type=='pointerup'&&moved<8)enter()};
cv.onwheel=e=>{e.preventDefault();if(mode!='opening')zoom=clamp(zoom*Math.exp(e.deltaY*.001),.5,1.5)};
cv.onkeydown=e=>{const k={ArrowLeft:[25,0],ArrowRight:[-25,0],ArrowUp:[0,-25],ArrowDown:[0,25]}[e.key];if(k){e.preventDefault();drag(...k)}if(e.key=='Enter'){e.preventDefault();enter()}idle=performance.now()};
const persp=(f,a)=>[f/a,0,0,0,0,f,0,0,0,0,-1.002,-1,0,0,-.2002,0];
const orbit=(y,p,R,c)=>[c[0]+Math.sin(y)*Math.cos(p)*R,c[1]+Math.sin(p)*R,c[2]+Math.cos(y)*Math.cos(p)*R];
function frame(now){const dt=Math.min(now-last,50);last=now;let open=0,fade=0,push=0;
 if(mode=='out'){if(!pts.size){yaw+=vel;vel*=Math.pow(.9,dt/16);if(auto&&now-idle>1500)yaw+=dt*.00022}else vel*=.8}
 if(mode=='opening'){const t=(now-t0)/1000,k=ease(t/.9);yaw=yaw0*(1-k);pit=pit0+(.06-pit0)*k;zoom=zoom0+(1-zoom0)*k;open=ease((t-.8)/1.9);push=ease((t-1.9)/1.9);fade=ease((t-3.1)/.7);
  if(t>3.9){mode='in';t0=now;$('bar').hidden=false;$('title').hidden=true;go(0)}}
 if(mode=='in')fade=1-ease((now-t0)/700);
 $('fade').style.opacity=fade;
 const d=Math.min(devicePixelRatio||1,2),w=cv.clientWidth*d|0,h=cv.clientHeight*d|0;if(cv.width!=w||cv.height!=h){cv.width=w;cv.height=h}
 const asp=w/h,inside=mode=='in';let eye,tg,f=1/Math.tan(.32);
 if(!inside){const R0=Math.max(11.9*f/asp,10.5*f)*zoom+7,c=[0,5-2.7*push,4.2*push];eye=orbit(yaw,pit,R0+(7.5-R0)*push,c);tg=c}
 else if(!room){if(!pts.size&&auto&&now-idle>4000)hy+=dt*.00008;eye=orbit(hy,hp,Math.max(12*f/Math.max(asp,.66),10*f)*zoom+5,[0,0,0]);tg=[0,0,0]}
 else{const[,e,t]=ROOMS[room],v=sub(t,e),a=Math.atan2(v[0],v[2])+lx,el=Math.atan2(v[1],Math.hypot(v[0],v[2]))-ly;eye=e;tg=[e[0]+Math.sin(a)*Math.cos(el),e[1]+Math.sin(el),e[2]+Math.cos(a)*Math.cos(el)];f=1/Math.tan(clamp(Math.atan(.9/asp),.55,.8)*zoom)}
 if(story&&camT){const k=Math.min(1,dt*.006);cam=cam?[mix(cam[0],camT[0],k),mix(cam[1],camT[1],k)]:camT;eye=cam[0];tg=[cam[1][0]-lx*.6,cam[1][1]-ly*.6,cam[1][2]];f=1/Math.tan(clamp(Math.atan(.5/asp),.6,.74));if(asp>1)tg[1]+=.12}
 const vp=mul(persp(f,asp),look(eye,tg));
 gl.viewport(0,0,w,h);gl.disable(2929);gl.useProgram(bg);gl.uniform2f(U(bg,'res'),w,h);gl.drawArrays(4,0,3);gl.enable(2929);gl.clear(256);
 gl.activeTexture(gl.TEXTURE0);gl.bindTexture(3553,inside?sIn:sOut);
 pass(main,vp,inside?1:-1,inside?lm2:lm,open,inside?1:0);gl.uniform3fv(U(main,'eye'),eye);gl.uniform3fv(U(main,'sun'),inside?sun2:sun);gl.uniform1i(U(main,'sm'),0);gl.uniform1i(U(main,'tx'),1);
 gl.uniform1f(U(main,'eve'),home_.eve);pins(vp);
 if(inside){gl.drawArrays(4,N,NH-N);if(room)gl.drawArrays(4,NH,NC-NH);dynamic(now,vp)}
 else{gl.drawArrays(4,0,N);gl.clear(256);gl.uniform1f(U(main,'flip'),1);gl.enable(3042);gl.blendFunc(770,771);gl.drawArrays(4,F,6);gl.disable(3042);gl.drawArrays(4,0,N)}
 requestAnimationFrame(frame)}
/* ===== party story + interactions ===== */
const T=(x,y,z)=>[1,0,0,0,0,1,0,0,0,0,1,0,x,y,z,1],RY=a=>{const c=Math.cos(a),s=Math.sin(a);return[c,0,-s,0,0,1,0,0,s,0,c,0,0,0,0,1]},RX=a=>{const c=Math.cos(a),s=Math.sin(a);return[1,0,0,0,0,c,s,0,0,-s,c,0,0,0,0,1]},SC=(x,y=x,z=x)=>[x,0,0,0,0,y,0,0,0,0,z,0,0,0,0,1],M=(...a)=>a.reduce(mul);
const I=T(0,0,0),mix=(a,b,t)=>Array.isArray(a)?a.map((v,i)=>v+(b[i]-v)*t):a+(b-a)*t;
function draw(r,m=I){gl.uniformMatrix4fv(U(main,'mdl'),false,m);gl.drawArrays(4,r[0],r[1])}
const man={p:[-10.1,0,3.75],a:1.4,sit:0,armR:-.2,armL:0,walk:0,talk:0,show:0},kid={p:[-1.2,0,1.3],a:0,sit:0,armR:0,armL:0,walk:0,talk:0,show:0};
function person(s,P,now){if(!s.show)return;const drop=s.sit*-.36,sw=s.walk?Math.sin(now/130)*.5:0,bob=s.walk?Math.abs(Math.sin(now/130))*.04:Math.sin(now/700)*.008;
 const B=M(T(s.p[0],bob,s.p[2]),RY(s.a)),U_=M(B,T(0,drop,0));
 if(s.sit>.5)draw(P.sit,B);else for(const[k,d]of[[0,1],[1,-1]])draw(P.legs[k],M(B,T(0,.95,0),RX(sw*d),T(0,-.95,0)));
 draw(P.torso,U_);const H=M(U_,T(0,1.62,0),RX(s.talk?Math.sin(now/110)*.045:Math.sin(now/900)*.015),T(0,-1.62,0));draw(P.head,H);if(!s.talk&&P.mouth)draw(P.mouth,H);if(P.mouth&&s.talk)draw(P.mouth,M(H,T(0,1.705,0),SC(.8,1.5+Math.abs(Math.sin(now/80))*2,1),T(0,-1.705,0)));
 for(const[k,x,v]of[[0,-.31,s.armR],[1,.31,s.armL]])draw(P.arm[k],M(U_,T(x,1.46,0),RX(v+(s.walk?sw*(k?1:-1)*.7:0)),T(-x,-1.46,0)));
 return H}
/* dialogue */
let run=0,story=false,cam=null,camT=null,act=null;
const wait=(ms,id)=>new Promise((r,j)=>setTimeout(()=>id==run?r():j('stop'),ms));
async function say(who,text,id,s){$('say').hidden=false;$('who').textContent=who;$('line').textContent=text;const L=[].concat(s||[]);L.forEach(x=>x.talk=1);
 let done=false;if('speechSynthesis'in window&&!muted){const u=new SpeechSynthesisUtterance(text.replace(/\.{2,}/g,', ').replace(/anjuuu/i,'Anju'));u.pitch=who=='Daughter'?1.5:.75;u.rate=.92;const vs=speechSynthesis.getVoices().filter(v=>v.lang.startsWith('en'));const want=who=='Daughter'?/female|samantha|zira|veena/i:/\bmale|daniel|david|rishi/i;const v=vs.find(v=>want.test(v.name));if(v)u.voice=v;u.onend=u.onerror=()=>done=true;speechSynthesis.speak(u)}else done=true;
 const min=1200+text.length*55,t=Date.now();try{while(Date.now()-t<min||(!done&&Date.now()-t<min+5000))await wait(100,id)}finally{L.forEach(x=>x.talk=0)}}
/* one action at a time: tap the button, or swipe */
function ask(label,id,swipe=0){return new Promise((r,j)=>{const b=$('act');b.hidden=false;b.textContent=label;let got=0;$('meter').hidden=!swipe;$('fill').style.width='0';
 const end=()=>{act=null;b.hidden=true;$('meter').hidden=true;id==run?r():j('stop')};
 act={swipe,add(n){if(!swipe)return;got+=n;this.frac=Math.min(1,got/swipe);$('fill').style.width=this.frac*100+'%';if(this.on)this.on(this.frac);if(got>=swipe)end()},frac:0};
 b.onclick=()=>{audio();if(swipe){act.add(swipe/6);blip(500)}else{blip(700);end()}}})}
function blip(f){audio();note(f,0,.18,.18,'triangle',f*1.5)}
function noise(len,vol,freq){audio();const n=ac.sampleRate*len|0,b=ac.createBuffer(1,n,ac.sampleRate),d=b.getChannelData(0);for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*(1-i/n);const s=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();s.buffer=b;f.type='lowpass';f.frequency.value=freq;g.gain.value=vol;s.connect(f);f.connect(g);g.connect(out);s.start()}
async function tween(ms,fn,id){const t=performance.now();let k=0;while(k<1){await wait(30,id);k=Math.min(1,(performance.now()-t)/ms);fn(ease(k))}}
async function walk(s,to,ms,id,face){const from=s.p.slice();s.a=Math.atan2(to[0]-from[0],to[2]-from[2]);s.walk=1;try{await tween(ms,k=>s.p=mix(from,to,k),id)}finally{s.walk=0}if(face!=null)s.a=face}
const S0=()=>({flour:0,egg:0,choc:0,whisk:0,spin:0,cake:null,lit:1,cut:0,knife:null,slice:null,smear:0,kitchen:0,dining:0});
let st=S0();
function stopStory(){run++;story=false;act=null;st=S0();man.show=kid.show=0;for(const i of['say','act','meter','end'])$(i).hidden=true;$('confetti').textContent='';if(window.speechSynthesis)speechSynthesis.cancel()}
const DCAM=[[-4,2.25,7.65],[-4,1.12,4.5]];
async function party(){stopStory();const id=run;story=true;lx=ly=0;zoom=1;mode='in';$('bar').hidden=true;$('title').hidden=true;$('hint').textContent='';audio();
 try{
 /* kitchen */
 room=3;st.kitchen=1;camT=[[-7.55,2.3,4.4],[-9.6,1.2,4.25]];cam=null;Object.assign(man,{show:1,sit:0,p:[-10.1,0,3.8],a:1.35,armR:-.3,armL:0});
 await say('Him',"Chef Anjali! Let's bake your birthday cake.",id,man);
 await ask('Add the flour',id);st.flour=1;noise(.5,.3,900);
 await ask('Crack the eggs',id);st.egg=1;noise(.12,.6,3000);
 await ask('Pour in the chocolate',id);st.choc=1;blip(300);
 const p=ask('Swipe in circles to whisk',id,2600);let a=false,b=false;const talk=[say('Him','Whoa, nice whisk....',id,man)];
 act.on=f=>{st.spin+=.55;st.whisk=f;man.armR=-.5+Math.sin(st.spin)*.25;if(Math.random()<.3)noise(.1,.12,1800);if(f>.4&&!a){a=true;talk.push(talk[0].then(()=>say('Him','Come on Anjuuu, put some arm in it..',id,man)))}};
 talk.forEach(t=>t.catch(()=>{}));await p;await Promise.all(talk);await say('Him',"That's right...",id,man);
 await ask('Put it in the oven',id);st.kitchen=0;blip(900);await say('Him','Perfect. Go sit down, I will meet you at the table.',id,man);
 /* dining */
 room=2;st.dining=1;camT=DCAM;cam=null;Object.assign(man,{sit:1,p:[-4.98,0,4.15],a:.62,armR:-.7,armL:-.7});
 await ask('Sit with him',id);
 await say('Him','Anyways, hope you are doing well..',id,man);
 await say('Him','Hope you like this birthday present...',id,man);
 await say('Him','I could have sent birthday money, but I have no idea where to send, so... I decided to make this...',id,man);
 await say('Him','Happy birthday, my best friend... I hope you win in everything.',id,man);
 await ask('Bring in the cake',id);$('say').hidden=true;
 Object.assign(kid,{show:1,p:[-1.1,0,1.5],armR:-1.15,armL:-1.15});const carry=setInterval(()=>{if(st.cake&&st.cake.held)st.cake.p=[kid.p[0]+Math.sin(kid.a)*.5,1.02,kid.p[2]+Math.cos(kid.a)*.5]},16);
 st.cake={p:[-1.1,1,2],held:1};
 try{await walk(kid,[-3.25,0,2.55],3200,id,-.8);Object.assign(man,{sit:0,armR:0,armL:0});await walk(man,[-4.55,0,2.6],1300,id,.9)}finally{clearInterval(carry)}
 st.cake.held=0;man.armR=man.armL=-1.1;kid.armR=kid.armL=0;const from=st.cake.p.slice();
 const set=tween(3800,k=>{st.cake.p=mix(from,[-4,.86,5],k);st.cake.p[1]+=Math.sin(k*Math.PI)*.45;man.p=mix([-4.55,0,2.6],[-5.05,0,4.55],k);man.a=mix(.9,1.2,k)},id);set.catch(()=>{});
 await say('Daughter',"Oh mom, I missed you... Hope you're doing well.",id,kid);await set;man.armR=man.armL=0;man.a=.7;
 await walk(kid,[-2.98,0,4.45],1100,id,-.7);
 await ask('Blow out the candles',id);noise(1,.7,700);await wait(450,id);st.lit=0;[784,1047,1319].forEach((f,i)=>note(f,i*.1,.5,.15));
 await ask('Pick up the knife',id);st.knife=[-3.62,1.55,5.25];
 const c=ask('Swipe across the cake to cut',id,500);act.on=f=>{st.knife=[-3.8+Math.sin(f*19)*.12,1.62-f*.5,5.3];if(Math.random()<.25)noise(.08,.1,2500)};await c;st.knife=null;
 await tween(700,k=>st.cut=k,id);man.armR=kid.armR=-2.4;confetti(40);
 await say('Him and Daughter','Happy birthday!',id,[man,kid]);man.armR=kid.armR=0;
 await ask('Give a piece to your daughter',id);const s0=[-4,.9,5.42];st.slice=s0;
 await tween(1100,k=>{st.slice=mix(s0,[-3.22,1.28,4.65],k);st.slice[1]+=Math.sin(k*3.14)*.35;kid.armR=-1.2*k},id);blip(880);await say('Daughter','Thank you, mom!',id,kid);
 await ask('Rub cake on his face 😄',id);const s1=[-4,1.2,5.4];st.cream=s1;await tween(600,k=>st.cream=mix(s1,[-4.85,1.6,4.35],k),id);st.cream=null;st.smear=1;noise(.35,.9,600);man.armR=man.armL=-2;
 await say('Him','Heyyy! Anjuuu! My face!',id,man);man.armR=man.armL=0;await say('Daughter','Ha ha ha! Perfect shot, mom!',id,kid);
 /* song */
 audio();song(0);man.armR=man.armL=kid.armR=kid.armL=0;
 for(const[l,ms]of[['Happy birthday to you...',2700],['Happy birthday to you...',2800],['Happy birthday dear Anjali...',3300],['Happy birthday to you!',3200]]){$('say').hidden=false;$('who').textContent='Him and Daughter ♪';$('line').textContent=l;man.talk=kid.talk=1;confetti(18);
  await tween(ms,k=>{man.armR=man.armL=kid.armR=kid.armL=-1.25-Math.abs(Math.sin(k*18))*.18},id)}
 man.talk=kid.talk=0;await wait(900,id);$('say').hidden=true;$('end').hidden=false;
 }catch(e){if(e!='stop')throw e}}
function confetti(n){for(let i=0;i<n;i++){const s=document.createElement('i');s.style.cssText=`left:${Math.random()*100}%;background:hsl(${Math.random()*360} 90% 62%);animation-delay:${Math.random()*.8}s;animation-duration:${2.4+Math.random()*2}s`;$('confetti').append(s);setTimeout(()=>s.remove(),5500)}}
$('act').hidden=true;
$('again').onclick=party;$('home').onclick=()=>{stopStory();$('bar').hidden=false;go(0)};$('quit').onclick=$('home').onclick;
/* house interactions: pins on objects */
const home_={tv:0,fridge:0,bubbles:0,eve:0};let fr=0;
const PINS=[[1,[2.4,1.7,1.3],'TV on / off',()=>{home_.tv^=1;blip(600)}],[3,[-6.65,1.5,6.9],'Open fridge',()=>{home_.fridge^=1;noise(.25,.4,500)}],[3,[-8.9,1.35,4.4],'Bake with him',()=>party()],[2,[-4,1.3,4.5],'Start the party',()=>party()],[8,[10.6,1,5.4],'Bubble bath',()=>{home_.bubbles^=1;[700,900,1100,1300].forEach((f,i)=>note(f,i*.07,.12,.12,'sine',f*1.8))}],[4,[-9.35,1,-5.4],'Squish the bed',()=>{blip(240)}]];
for(const i of[4,5,6,7])PINS.push([i,[-9+(i-4)*6+1.3,1.4,-6.9],'Lamp: day / night',()=>{home_.eve^=1;blip(450)}]);
PINS.forEach(p=>{const b=document.createElement('button');b.className='pin';b.textContent=p[2];b.hidden=true;b.onclick=()=>{audio();p[3]()};document.body.append(b);p.el=b});
function pins(vp){for(const p of PINS){const v=[0,1,2,3].map(i=>vp[i]*p[1][0]+vp[4+i]*p[1][1]+vp[8+i]*p[1][2]+vp[12+i]);const x=v[0]/v[3],y=v[1]/v[3],on=mode=='in'&&!story&&room==p[0]&&v[3]>0&&Math.abs(x)<1&&Math.abs(y)<1;p.el.hidden=!on;
 if(on){p.el.style.left=Math.max(80,Math.min(cv.clientWidth-80,(x+1)/2*cv.clientWidth))+'px';p.el.style.top=Math.max(130,Math.min(cv.clientHeight-130,(1-y)/2*cv.clientHeight))+'px'}}}
function dynamic(now,vp){gl.uniform1f(U(main,'ins'),1);const H=person(man,HIM,now);if(H&&st.smear)draw(SMEAR,H);person(kid,KID,now);
 if(home_.tv)draw(TVON);fr=mix(fr,home_.fridge,.08);draw(FRIDGE,M(T(-6.18,0,6.9),RY(fr*1.9),T(6.18,0,-6.9)));
 if(home_.bubbles)draw(BUBBLES,T(0,Math.sin(now/350)*.025,0));
 if(st.kitchen){const o=T(-8.62,1.02,4.5);draw(BOWL,o);if(st.flour)draw(st.choc?(st.whisk>.5?BATTER:LUMPS):FLOUR,M(o,RY(st.spin)));if(st.egg&&st.whisk<.3)draw(EGGS,M(o,RY(st.spin)));draw(WHISK,M(o,T(Math.cos(st.spin)*.09,0,Math.sin(st.spin)*.09)))}
 const ck=st.cake?st.cake.p:st.dining?null:[-4,.86,4.5];
 if(ck){const o=T(...ck);draw(CAKE,o);const w=M(o,T(0,0,st.cut*.12));if(!st.slice)draw(WEDGE,w);draw(CANDLES,o);if(st.lit)draw(FLAMES,M(o,T(0,.62,0),SC(1,1+Math.sin(now/70)*.18,1),T(0,-.62,0)))}
 if(st.slice)draw(WEDGE,M(T(...st.slice),SC(.9),T(0,0,-.25)));if(st.knife)draw(KNIFE,T(...st.knife));if(st.cream)draw(CREAM,T(...st.cream));
 draw([0,0]);gl.uniformMatrix4fv(U(main,'mdl'),false,I)}
requestAnimationFrame(frame);
</script>
</html>

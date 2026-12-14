# A-Lenda-dos-Reinos-Perdidos

<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="theme-color" content="#14231f"><title>A Lenda dos Reinos Perdidos — v0.3</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101a1a;color:#f8edcf;font-family:system-ui,sans-serif;touch-action:none}
#stage{position:relative;width:100%;height:100%;display:flex;align-items:center;justify-content:center;background:radial-gradient(#304b3d,#101a1a)}
canvas{width:min(100vw,177.78vh);height:min(56.25vw,100vh);image-rendering:pixelated;border:2px solid #8b966d;background:#284b37;box-shadow:0 0 28px #000b}
#hud{position:absolute;top:max(7px,env(safe-area-inset-top));left:8px;right:8px;display:flex;justify-content:space-between;gap:7px;pointer-events:none;text-shadow:1px 2px #101713}
.panel{background:#14221ee8;border:2px solid #9b9a70;border-radius:8px;padding:5px 7px;font-size:10px;min-width:110px}
.bar{height:6px;background:#422b2b;border:1px solid #c0ad83;margin-top:2px;border-radius:4px;overflow:hidden}.fill{height:100%;background:#d94d4d;width:100%}#mana{background:#4c9bd6}#xp{background:#e6c65d}
#controls{position:absolute;inset:0;pointer-events:none}#stick{position:absolute;left:15px;bottom:max(15px,env(safe-area-inset-bottom));width:108px;height:108px;border:2px solid #e4e7cf99;border-radius:50%;background:#e4e7cf20;pointer-events:auto;touch-action:none}#nub{position:absolute;left:30px;top:30px;width:44px;height:44px;border:2px solid #fff9;border-radius:50%;background:#e4e7cf9c}
.actions{position:absolute;right:13px;bottom:max(18px,env(safe-area-inset-bottom));display:flex;align-items:end;gap:6px;pointer-events:auto}.action{border-radius:50%;color:white;font-weight:900;border:2px solid #f1d69c;background:#233e64dd;box-shadow:0 3px #101b28;padding:0}.action:active{transform:translateY(2px)}#hit{width:68px;height:68px;background:#9c3e35ef;font-size:11px}#roll{width:52px;height:52px;background:#345e82ed;font-size:9px}#talk,#bag{width:48px;height:48px;background:#87652ded;font-size:9px}
#hint{position:absolute;bottom:3px;left:50%;transform:translateX(-50%);font-size:9px;background:#101b24bb;padding:3px 7px;border-radius:5px;white-space:nowrap;pointer-events:none}
#toast{position:absolute;top:22%;left:50%;transform:translateX(-50%);font-weight:900;text-align:center;text-shadow:2px 2px #172018;opacity:0;transition:opacity .2s;pointer-events:none}
#overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;padding:15px;background:#0b1514df}
#box{width:min(440px,94vw);max-height:88%;overflow:auto;background:#1b3028;border:3px solid #c5a76a;border-radius:12px;padding:18px;text-align:center;box-shadow:0 10px 35px #000b}
h1{font:bold clamp(23px,5vw,34px)/1.05 Georgia,serif;color:#f5d58b;margin:0 0 9px}
button{cursor:pointer} .mainbtn{padding:10px 20px;border:2px solid #f2d59a;border-radius:8px;background:#ad7438;color:white;font-weight:900;font-size:14px;margin:5px}
.small{font-size:12px;line-height:1.4;color:#dbe0ca}.row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:8px;border-bottom:1px solid #ffffff22;text-align:left;font-size:13px}.row button{background:#986b36;color:white;border:1px solid #e4c58a;border-radius:6px;padding:6px 9px;font-weight:800}.tabs{display:flex;gap:5px;justify-content:center;margin:7px 0}.tabs button{background:#314b3d;color:#fff;border:1px solid #9b9a70;border-radius:6px;padding:7px 10px}
@media(min-width:700px){#stick{width:120px;height:120px}#nub{left:34px;top:34px}}
</style></head>
<body><div id="stage">
<canvas id="game" width="480" height="270"></canvas>
<div id="hud">
 <div class="panel"><b>PORTADOR DO FRAGMENTO · Nv. <span id="level">1</span></b><div>VIDA <span id="hpv">100/100</span></div><div class="bar"><div class="fill" id="hp"></div></div><div>MANA <span id="mpv">50/50</span></div><div class="bar"><div class="fill" id="mana"></div></div><div>EXP <span id="xpv">0/40</span></div><div class="bar"><div class="fill" id="xp"></div></div><div>OURO: <span id="gold">20</span></div></div>
 <div class="panel" style="text-align:right"><b id="region">VILA DE VALEN</b><div id="goal">Fale com o ferreiro</div><div id="foes">Missões: 0/2</div></div>
</div>
<div id="controls"><div id="stick"><div id="nub"></div></div><div class="actions"><button class="action" id="bag">BOLSA</button><button class="action" id="talk">FALAR</button><button class="action" id="roll">ESQ.</button><button class="action" id="hit">ATACAR</button></div><div id="hint">Mova-se · FALAR perto de NPC · BOLSA para itens</div></div>
<div id="toast"></div>
<div id="overlay"><div id="box"><h1>A Lenda dos<br>Reinos Perdidos</h1><p style="color:#f5d58b;font-weight:800">VERSÃO 0.3 · VILA DE VALEN</p><p class="small">A vila é seu ponto de partida. Converse com a anciã e o ferreiro, compre uma poção e prepare-se para explorar a Floresta de Eldwyn.</p><p class="small">Toque no botão FALAR perto de um personagem. Use BOLSA para ver itens e consumir poções.</p><button class="mainbtn" id="start">ENTRAR NA AVENTURA</button><button class="mainbtn" id="continue" style="display:none">CONTINUAR SALVAMENTO</button></div></div>
</div>
<script>
(()=>{
const c=document.getElementById('game'),g=c.getContext('2d'),W=480,H=270;g.imageSmoothingEnabled=false;
const $=id=>document.getElementById(id);
let mode='menu',last=0,time=0,toastT=0,scene=0,joy={x:0,y:0},keys={},attack=false,roll=false,particles=[];
let hero={x:85,y:175,hp:100,max:100,mp:50,maxmp:50,xp:0,lv:1,dir:0,walk:0,atk:0,cd:0,dodge:0,inv:0,gold:20,potions:1,sword:1,armor:0};
let mobs=[],talkedElder=false,talkedSmith=false,questForest=false,questDone=false,portal=false,shopOpen=false,bagOpen=false;
let npcs=[{name:'Anciã Mira',x:155,y:105,type:'elder'},{name:'Ferreiro Borin',x:315,y:170,type:'smith'}];
function say(s){$('toast').textContent=s;$('toast').style.opacity=1;toastT=2.1}
function rect(x,y,w,h,col){g.fillStyle=col;g.fillRect(Math.round(x),Math.round(y),w,h)}
function drawWorld(){
 if(scene===0){rect(0,0,W,H,'#46734b');for(let y=0;y<H;y+=16)for(let x=0;x<W;x+=16)if((x*3+y*7)%9<3)rect(x+3,y+5,2,2,'#588650');
 // cottages
 [[25,35],[335,35],[345,185]].forEach(([x,y])=>{rect(x,y,65,42,'#79523a');rect(x-5,y-7,75,14,'#49332c');rect(x+8,y+10,12,15,'#e4b85c');rect(x+42,y+11,12,13,'#e4b85c');rect(x+28,y+23,12,19,'#3a2b25')});
 // well and plaza
 rect(210,65,38,9,'#aaa18a');rect(217,54,24,12,'#6b6555');rect(222,50,14,6,'#4b4339');rect(195,90,85,35,'#b69a68');
 // fences
 for(let x=15;x<150;x+=14){rect(x,220,3,22,'#704c31');rect(x,218,10,3,'#9b7143')}
 }else if(scene===1){rect(0,0,W,H,'#315a3d');for(let y=8;y<H;y+=16)for(let x=8;x<W;x+=16){if((x*7+y*11)%13<4)rect(x,y,2,2,'#4c7748')}
 for(let i=0;i<9;i++){let x=20+i*57,y=30+(i%3)*18;rect(x-8,y-4,16,10,'#20432e');rect(x-5,y-11,12,9,'#2c5b38');rect(x-2,y-16,7,7,'#397047')}
 for(let y=0;y<H;y+=3)rect(220+Math.sin(y*.024)*25,y,42,3,'#927e58');
 if(portal){rect(425,105,22,54,'#342c2c');rect(429,109,14,46,'#6ec2ae')}
 }else{rect(0,0,W,H,'#555449');for(let i=0;i<6;i++){let x=20+i*80;rect(x,35,30,8,'#383a36');rect(x+5,27,20,9,'#81765d')}}
 rect(0,0,W,5,'#1d3829');rect(0,H-5,W,5,'#1d3829');rect(0,0,5,H,'#1d3829');rect(W-5,0,5,H,'#1d3829');
}
function drawHero(){let x=hero.x,y=hero.y,w=Math.sin(hero.walk*11);rect(x-6,y+6,12,3,'#1b2b22');rect(x-5,y-3+Math.abs(w)*2,10,12,'#244c91');rect(x-4,y-7,8,10,'#d6b977');rect(x-4,y+7,3,5+Math.max(0,w*2),'#4b392d');rect(x+1,y+7,3,5+Math.max(0,-w*2),'#4b392d');rect(x-5,y-13,10,7,'#4b3025');rect(x-4,y-9,8,7,'#d9a978');rect(x-2,y-6,2,2,'#222');rect(x+2,y-6,2,2,'#222');if(hero.atk>0){g.strokeStyle='#fff0a0';g.lineWidth=3;g.beginPath();g.arc(x,y,18,-1.2,1.2);g.stroke()}else rect(x+7,y-7,3,13,'#d9e1e7');if(hero.inv>0&&Math.floor(time*18)%2===0){g.strokeStyle='#b7efff';g.strokeRect(x-9,y-15,18,28)}}
function drawNpc(n){let x=n.x,y=n.y;rect(x-6,y+5,12,3,'#283323');rect(x-5,y-3,10,12,n.type==='elder'?'#8c6ca5':'#965d37');rect(x-4,y-11,8,9,'#d9ad83');rect(x-5,y-13,10,4,n.type==='elder'?'#ddd4c2':'#493126');rect(x-2,y-6,2,2,'#222');rect(x+2,y-6,2,2,'#222');g.fillStyle='#ffe58a';g.font='8px sans-serif';g.textAlign='center';g.fillText(n.name,x,y-18);if(Math.hypot(hero.x-x,hero.y-y)<40){g.fillText('!',x,y-27)}}
function drawMob(m){let x=m.x,y=m.y;rect(x-7,y+5,14,3,'#21382a');if(m.type==='slime'){rect(x-8,y-5,16,11,m.flash?'#fff':'#68c86b');rect(x-5,y-9,10,5,'#85e17b');rect(x-4,y-2,2,3,'#16271d');rect(x+3,y-2,2,3,'#16271d')}else if(m.type==='skeleton'){rect(x-5,y-3,10,11,'#c8c7b5');rect(x-6,y-11,12,9,'#ddd9c5');rect(x-4,y-8,3,3,'#242323');rect(x+2,y-8,3,3,'#242323')}else{rect(x-6,y-5,12,12,m.flash?'#fff':'#478e4d');rect(x-5,y-11,10,8,'#65aa52');rect(x-3,y-5,2,2,'#ffdb72');rect(x+2,y-5,2,2,'#ffdb72')}if(m.hp<m.max){rect(x-9,y-15,18,3,'#362528');rect(x-9,y-15,18*m.hp/m.max,3,'#dc5149')}}
function draw(){drawWorld();if(scene===0)npcs.forEach(drawNpc);mobs.forEach(drawMob);particles.forEach(p=>rect(p.x,p.y,3,3,p.col));drawHero();g.strokeStyle='#17291e';g.lineWidth=4;g.strokeRect(2,2,W-4,H-4)}
function mob(type,x,y){let hp=type==='skeleton'?40:type==='goblin'?34:25;return{x,y,type,hp,max:hp,speed:type==='goblin'?34:23,cd:.5,flash:0}}
function spawn(){mobs=[];portal=false;if(scene===1)mobs=[mob('slime',150,75),mob('slime',220,200),mob('skeleton',320,70),mob('goblin',355,190),mob('slime',270,130)];if(scene===2)mobs=[{...mob('skeleton',340,130),type:'boss',hp:160,max:160,speed:24}]}
function particlesAt(x,y,col){for(let i=0;i<6;i++)particles.push({x,y,vx:(Math.random()-.5)*60,vy:(Math.random()-.5)*60,t:.4,col})}
function nearestNpc(){let found=null,dist=42;npcs.forEach(n=>{let d=Math.hypot(hero.x-n.x,hero.y-n.y);if(d<dist){dist=d;found=n}});return found}
function showPanel(title,body,buttons){mode='panel';$('box').innerHTML='<h1>'+title+'</h1><div class="small">'+body+'</div>'+buttons+'<p><button class="mainbtn" id="close">FECHAR</button></p>';$('overlay').style.display='flex';$('close').onclick=closePanel}
function closePanel(){$('overlay').style.display='none';mode='play';shopOpen=false;bagOpen=false}
function talk(){if(scene!==0){say('Não há ninguém por perto.');return}let n=nearestNpc();if(!n){say('Aproxime-se de um morador para conversar.');return}
 if(n.type==='elder'){talkedElder=true;showPanel('Anciã Mira','“O fragmento que você carrega reagiu à floresta. Criaturas corrompidas cercam a trilha. Vá até Eldwyn e descubra o que despertou.”<br><br><b>Missão principal:</b> Derrote as criaturas na floresta e investigue as ruínas.','<button class="mainbtn" id="accept">ACEITAR MISSÃO</button>');$('accept').onclick=()=>{questForest=true;closePanel();say('Missão aceita: investigue a Floresta de Eldwyn!');save()}}
 else{talkedSmith=true;showPanel('Ferreiro Borin','“Uma boa lâmina pode salvar sua vida. Tenho uma espada reforçada e poções para viajantes.”','<button class="mainbtn" id="shop">ABRIR LOJA</button>');$('shop').onclick=shop}}
function shop(){let b='<div class="row"><span>Espada reforçada (+dano) — 15 ouro</span><button id="buySword">COMPRAR</button></div><div class="row"><span>Poção de vida (+45 PV) — 8 ouro</span><button id="buyPotion">COMPRAR</button></div><div class="row"><span>Armadura de couro (+20 PV máx.) — 18 ouro</span><button id="buyArmor">COMPRAR</button></div><p>Seu ouro: <b>'+hero.gold+'</b></p>';showPanel('Loja do Ferreiro',b,'');$('buySword').onclick=()=>{if(hero.gold>=15&&!hero.sword){hero.gold-=15;hero.sword=1;say('Espada reforçada comprada!')}else say(hero.sword?'Você já tem essa espada.':'Ouro insuficiente.');shop()};$('buyPotion').onclick=()=>{if(hero.gold>=8){hero.gold-=8;hero.potions++;say('Poção comprada!')}else say('Ouro insuficiente.');shop()};$('buyArmor').onclick=()=>{if(hero.gold>=18&&!hero.armor){hero.gold-=18;hero.armor=1;hero.max+=20;hero.hp+=20;say('Armadura equipada!')}else say(hero.armor?'Armadura já equipada.':'Ouro insuficiente.');shop()}}
function inventory(){let b='<div class="row"><span>Poção de vida: '+hero.potions+'</span><button id="usePot">USAR</button></div><div class="row"><span>Espada: '+(hero.sword?'Reforçada':'Básica')+'</span><span>Equipado</span></div><div class="row"><span>Armadura: '+(hero.armor?'Couro':'Túnica')+'</span><span>Equipado</span></div><div class="row"><span>Ouro</span><b>'+hero.gold+'</b></div>';showPanel('Mochila',b,'');$('usePot').onclick=()=>{if(hero.potions>0&&hero.hp<hero.max){hero.potions--;hero.hp=Math.min(hero.max,hero.hp+45);say('Você usou uma poção.');save()}else say(hero.potions?'Sua vida já está cheia.':'Você não tem poções.');inventory()}}
function save(){let data={hero,scene,talkedElder,talkedSmith,questForest,questDone};try{localStorage.setItem('reinosSave',JSON.stringify(data));say('Progresso salvo!')}catch(e){}}
function load(){try{let d=JSON.parse(localStorage.getItem('reinosSave'));if(!d)return false;Object.assign(hero,d.hero);scene=d.scene||0;talkedElder=d.talkedElder;talkedSmith=d.talkedSmith;questForest=d.questForest;questDone=d.questDone;spawn();return true}catch(e){return false}}
function update(dt){time+=dt;hero.cd=Math.max(0,hero.cd-dt);hero.atk=Math.max(0,hero.atk-dt);hero.inv=Math.max(0,hero.inv-dt);hero.dodge=Math.max(0,hero.dodge-dt);
 let dx=joy.x+(keys.d||keys.ArrowRight?1:0)-(keys.a||keys.ArrowLeft?1:0),dy=joy.y+(keys.s||keys.ArrowDown?1:0)-(keys.w||keys.ArrowUp?1:0),len=Math.hypot(dx,dy);if(len>1){dx/=len;dy/=len}if(Math.abs(dx)+Math.abs(dy)>.1){hero.walk+=dt;if(Math.abs(dx)>Math.abs(dy))hero.dir=dx>0?1:3;else hero.dir=dy>0?0:2;let sp=hero.dodge>0?195:88;hero.x+=dx*sp*dt;hero.y+=dy*sp*dt}
 hero.x=Math.max(13,Math.min(466,hero.x));hero.y=Math.max(24,Math.min(250,hero.y));
 if((attack||keys[' '])&&hero.cd<=0){hero.cd=.43;hero.atk=.22;mobs.forEach(m=>{let vx=m.x-hero.x,vy=m.y-hero.y,d=Math.hypot(vx,vy);if(d<38){m.hp-=hero.sword?27:20;m.flash=.12;particlesAt(m.x,m.y,'#f7d98b')}})}
 if((roll||keys.Shift)&&hero.dodge<=0){hero.dodge=.25;hero.inv=.42;roll=false}
 mobs.forEach(m=>{m.flash=Math.max(0,m.flash-dt);m.cd-=dt;let vx=hero.x-m.x,vy=hero.y-m.y,d=Math.hypot(vx,vy);if(d>19){m.x+=vx/(d||1)*m.speed*dt;m.y+=vy/(d||1)*m.speed*dt}if(d<20&&m.cd<=0&&hero.inv<=0){hero.hp-=m.type==='boss'?14:8;hero.inv=.65;m.cd=1.1;say('Você recebeu dano!')}});
 mobs=mobs.filter(m=>{if(m.hp<=0){hero.xp+=12;hero.gold+=m.type==='boss'?30:3;particlesAt(m.x,m.y,'#91e17c');return false}return true});
 if(hero.xp>=40){hero.xp-=40;hero.lv++;hero.max+=12;hero.hp=hero.max;say('Nível '+hero.lv+'!')}
 if(scene===1&&mobs.length===0&&!portal){portal=true;questDone=true;hero.gold+=20;say('Floresta limpa! +20 ouro. Portal aberto!');save()}
 if(scene===1&&portal&&hero.x>414&&hero.y>94&&hero.y<173){scene=2;hero.x=40;hero.y=135;spawn();say('Ruínas do Vigia: o guardião despertou!')}
 if(scene===2&&mobs.length===0){scene=0;hero.x=390;hero.y=220;questDone=true;spawn();say('Fragmento ancestral recuperado! Retorne a Valen.');save()}
 if(hero.hp<=0){hero.hp=hero.max;scene=0;hero.x=85;hero.y=175;spawn();say('Você foi resgatado e voltou à Vila de Valen.')}
 particles.forEach(p=>{p.x+=p.vx*dt;p.y+=p.vy*dt;p.t-=dt});particles=particles.filter(p=>p.t>0);
 if(toastT>0){toastT-=dt;if(toastT<=0)$('toast').style.opacity=0}
 $('level').textContent=hero.lv;$('hpv').textContent=Math.max(0,Math.ceil(hero.hp))+'/'+hero.max;$('hp').style.width=hero.hp/hero.max*100+'%';$('mpv').textContent=hero.mp+'/'+hero.maxmp;$('mana').style.width=hero.mp/hero.maxmp*100+'%';$('xpv').textContent=hero.xp+'/40';$('xp').style.width=hero.xp/40*100+'%';$('gold').textContent=hero.gold;$('region').textContent=['VILA DE VALEN','FLORESTA DE ELDWYN','RUÍNAS DO VIGIA'][scene];$('goal').textContent=scene===0?(questDone?'Fale com a Anciã Mira':'Fale com a Anciã Mira'):(scene===1?(portal?'Entre no portal':'Derrote os monstros'):'Derrote o guardião');$('foes').textContent=scene===0?'Missões: '+(questDone?'1':'0')+'/1':'Inimigos: '+mobs.length;
}
function loop(t){let dt=Math.min(.04,(t-last)/1000||0);last=t;if(mode==='play')update(dt);draw();requestAnimationFrame(loop)}
function start(){hero={x:85,y:175,hp:100,max:100,mp:50,maxmp:50,xp:0,lv:1,dir:0,walk:0,atk:0,cd:0,dodge:0,inv:0,gold:20,potions:1,sword:0,armor:0};scene=0;talkedElder=talkedSmith=questForest=questDone=false;spawn();mode='play';$('overlay').style.display='none';save()}
$('start').onclick=start;$('continue').onclick=()=>{if(load()){mode='play';$('overlay').style.display='none';say('Salvamento carregado!')}};
if(localStorage.getItem('reinosSave'))$('continue').style.display='inline-block';
$('talk').onclick=talk;$('bag').onclick=inventory;
window.addEventListener('keydown',e=>{keys[e.key]=true;if([' ','ArrowUp','ArrowDown','ArrowLeft','ArrowRight'].includes(e.key))e.preventDefault();if(e.key==='e')talk();if(e.key==='i')inventory()});window.addEventListener('keyup',e=>keys[e.key]=false);
let stick=$('stick'),nub=$('nub'),pid=null;function setJoy(e){let r=stick.getBoundingClientRect(),dx=e.clientX-r.left-r.width/2,dy=e.clientY-r.top-r.height/2,max=r.width*.34,d=Math.hypot(dx,dy);if(d>max){dx*=max/d;dy*=max/d}joy.x=dx/max;joy.y=dy/max;nub.style.transform=`translate(${dx}px,${dy}px)`}
stick.addEventListener('pointerdown',e=>{pid=e.pointerId;stick.setPointerCapture(pid);setJoy(e)});stick.addEventListener('pointermove',e=>{if(e.pointerId===pid)setJoy(e)});function release(){pid=null;joy={x:0,y:0};nub.style.transform='translate(0,0)'}stick.addEventListener('pointerup',release);stick.addEventListener('pointercancel',release);
$('hit').addEventListener('pointerdown',e=>{attack=true;$('hit').setPointerCapture(e.pointerId)});$('hit').addEventListener('pointerup',()=>attack=false);$('hit').addEventListener('pointercancel',()=>attack=false);$('roll').addEventListener('pointerdown',e=>{roll=true;$('roll').setPointerCapture(e.pointerId)});$('roll').addEventListener('pointerup',()=>roll=false);$('roll').addEventListener('pointercancel',()=>roll=false);
spawn();requestAnimationFrame(loop);
})();
</script></body></html>
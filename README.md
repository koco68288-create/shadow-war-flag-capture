# shadow-war-flag-capture
3D Shadow War: Capture the Flag 
<!doctype html><html lang="th"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<title>แนวรบเงา: ศึกชิงธง</title>
<meta name="claude:search" content="เกมยิง 3D มุมมองบุคคลที่หนึ่ง โหมดแย่งธงกับบอท มีตัวละครสี่แบบ ปลดล็อกปืนด้วยเหรียญ สี่แผนที่ และสรุป MVP (3D capture the flag FPS).">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html,body{height:100%;margin:0}body{background:#12202b;color:#fff;font-family:system-ui,sans-serif;overflow:hidden;touch-action:none;user-select:none;-webkit-user-select:none}
#g{position:relative;height:100%}canvas{display:block;touch-action:none}#g>div,#g>button{position:absolute}
#hud,#n{left:0;right:0;text-align:center;font-weight:700;text-shadow:0 1px 3px #000;pointer-events:none}#hp{left:50%;translate:-50% 0;top:48px;width:200px;height:22px;background:#000a;border:2px solid #fff;border-radius:6px;overflow:hidden;pointer-events:none}#hp i{position:absolute;left:0;top:0;bottom:0}#hp b{position:relative;display:block;text-align:center;line-height:22px;text-shadow:0 1px 3px #000}#hud{top:6px}#n{top:80px;font-size:20px;color:#ffe08a}
#x{left:50%;top:50%;translate:-50% -50%;font-size:26px;pointer-events:none}#red{inset:0;background:#c00;opacity:0;pointer-events:none}
#m{inset:0;background:#12202bf2;overflow:auto;z-index:3;text-align:center;padding:12px}#m h2,#m p{margin:6px}
button{font:inherit;font-weight:700;border:2px solid transparent;border-radius:8px;padding:8px 12px;margin:3px;background:#2d4454;color:#fff;touch-action:manipulation}
button.on{border-color:#f2c14e}.go{background:#f2c14e;color:#17242b}table{margin:8px auto;border-collapse:collapse}td,th{padding:2px 10px}
.t{width:52px;height:52px;border-radius:50%;padding:0;margin:0;background:#0008;border:2px solid #fff9;font-size:13px;touch-action:none}.t:active{background:#f2c14ecc}#bf,#bf2{font-size:28px}#j::after{content:'';position:absolute;left:30px;top:30px;width:50px;height:50px;border-radius:50%;background:#fffa;translate:var(--x,0) var(--y,0)}#g>#hp{top:auto;bottom:8px;width:min(220px,28vw)}#j{left:14px;bottom:14px;width:110px;height:110px;border-radius:50%;background:#fff3;border:2px solid #fff8}
.lobby .t,.lobby #j,.lobby #hp,.lobby #hud,.lobby #x,.lobby #n{display:none}#g>#m.lb{background:none}.lb>div{position:absolute;text-shadow:0 1px 3px #000}.top{top:8px;left:10px;right:10px;display:flex;justify-content:space-between;text-align:left}.side{left:8px;top:56px;display:flex;flex-direction:column;align-items:flex-start}.panel{right:8px;top:44px;bottom:112px;width:min(250px,52%);overflow:auto;touch-action:pan-y;background:#12202be6;border-radius:10px}.start{right:10px;bottom:10px;text-align:right}.start .go{display:block;font-size:24px;padding:14px 40px;margin:6px 0 0 auto}
#mm{position:absolute;right:6px;top:6px;width:min(128px,22vw);background:#000a;border:1px solid #fff8;pointer-events:none}.lobby #mm{display:none}.panel{bottom:150px}
#g>#hud{display:flex;justify-content:center;gap:2px}#hud span{background:#0c161ecc;padding:2px 10px;font-size:20px;min-width:34px;border-bottom:2px solid #7fd8ff}#hud small{display:block;font-size:9px}#g>#mm{left:68px;right:auto}#wp{right:6px;top:52px;background:#14608acc;padding:3px 12px;text-align:right;pointer-events:none;border-left:3px solid #7fd8ff}#wp b{font-size:26px}#feed{right:6px;top:118px;text-align:right;font-size:12px;pointer-events:none}#feed p{margin:2px 0;padding:2px 8px}#g>#hp{top:auto}.t.hex{width:58px;border:0;border-radius:0;font-size:22px;background:#1f8fbacc;clip-path:polygon(25% 0,75% 0,100% 50%,75% 100%,25% 100%,0 50%)}.lobby #wp,.lobby #feed,.lobby #g>#hud,#g.lobby>#hud{display:none}
#g>#hp{top:6px;bottom:auto;left:8px;translate:none;width:min(170px,24vw)}#g>#mm{left:8px;top:36px}#bi{left:146px!important;top:34px!important}#bm{left:146px!important;top:90px!important}
</style></head><body><div id="g">
<canvas id="mm" width="128" height="96"></canvas><div id="wp"></div><div id="feed"></div><div id="red"></div><div id="hud"></div><div id="n"></div><div id="hp"><i></i><b></b></div><div id="x">+</div><div id="j"></div>
<button class="t" id="bf" style="right:60px;bottom:70px;width:80px;height:80px">🔫</button><button class="t" id="bf2" style="left:18px;bottom:140px;width:60px;height:60px">🔫</button><button class="t" id="bw" style="right:80px;bottom:160px">🧊</button><button class="t" id="bj" style="right:6px;bottom:40px">โดด</button><button class="t" id="bc" style="right:80px;bottom:10px">หมอบ</button><button class="t" id="br" style="right:148px;bottom:30px">โหลด</button><button class="t" id="bz" style="right:10px;bottom:154px">ส่อง</button><button class="t hex" id="bq" style="left:calc(50% - 64px);bottom:36px">⚡</button><button class="t hex" id="bg" style="left:calc(50% + 6px);bottom:36px">💣</button><button class="t" id="bi" style="left:8px;top:8px">🎒</button><button class="t" id="bm" style="left:8px;top:68px">✚ ยา</button>
<div id="m"></div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=i=>document.getElementById(i),T=THREE,V=(x,y,z)=>new T.Vector3(x,y,z),GOAL=3;
const G=[{n:'ปืนเล็กยาว',cost:0,d:24,rate:8,mag:30,sp:.015,re:110,z:50,p:1},{n:'ปืนกลมือ',cost:100,d:16,rate:5,mag:36,sp:.035,re:85,z:55,p:1},{n:'ลูกซอง',cost:180,d:13,rate:45,mag:6,sp:.07,re:130,z:60,p:7},{n:'สไนเปอร์',cost:250,d:85,rate:65,mag:5,sp:0,re:150,z:20,p:1}];
G.forEach((g,i)=>g.k=i);
[...G,{n:'ปืนกล',d:20,rate:7,mag:80,sp:.04,re:220,z:55,p:1,k:4}].forEach((b,t)=>['พยัคฆ์','อินทรี','มังกร','หมาป่า','งูเห่า','คำราม','เงาจันทร์','เพลิง','น้ำแข็ง','พายุ'].forEach((s,j)=>{const m=.85+j%5*.075;G.push({...b,n:b.n+' '+s,cost:120+t*30+j*20,d:Math.round(b.d*m),rate:Math.max(4,Math.round(b.rate*m)),mag:Math.max(3,Math.round(b.mag*(j<5?1:1.25))),re:Math.round(b.re*(j<5?1:1.2))})}));
const C=[{n:'จู่โจม',i:'สมดุล สกิลเร่งความเร็ว',hp:100,v:.12,c:0,h:'#48525a'},{n:'เกราะหนัก',i:'ช้า สกิลโล่กันดาเมจ',hp:100,v:.095,c:1,h:'#c9a227'},{n:'สอดแนม',i:'ไว สกิลโดรนสอดแนม',hp:100,v:.14,c:2,h:'#3f6b45'},{n:'แพทย์',i:'สกิลฟื้นเลือดทีม',hp:100,v:.115,c:3,h:'#f2f2f2'}];
const MP=[{n:'เมืองร้าง',sky:'#b9b4a8',g:'#77736a',w:'#8d8378',l:.85,b:[[0,0,8,8,5],[14,-14,10,6,4],[18,10,6,9,6],[6,18,9,2,2],[26,-6,2,9,3],[8,-22,3,3,1.2]]},
{n:'ป่าลึกลับ',sky:'#5f7f78',g:'#3d5a38',w:'#5a4330',l:.7,tree:1,b:[[0,0,3,3,7],[8,9,2,2,7],[12,-8,2,2,7],[19,3,2,2,7],[24,-16,2,2,7],[5,-19,2,2,7],[16,20,2,2,7],[28,9,2,2,7],[3,-9,4,2,1.2],[21,-4,3,3,1.2]]},
{n:'ฐานทัพ',sky:'#a9c6cf',g:'#8a9270',w:'#66767d',l:.85,b:[[0,0,4,16,3],[14,-14,10,1.5,3],[16,12,1.5,10,3],[27,0,1.5,9,3],[8,19,3,3,1.2],[22,-4,3,3,1.2],[5,-24,6,3,2]]},
{n:'สนามรบกลางคืน',sky:'#0b1426',g:'#2b3340',w:'#4a5568',l:.45,b:[[0,-10,12,1.5,3],[10,4,3,3,2],[17,-18,8,1.5,3],[20,12,1.5,8,3],[26,-6,3,3,1.2],[5,20,6,2,1.6]]},
{n:'เมืองฝนนีออน',sky:'#647c87',g:'#38474d',w:'#46555c',l:.7,neon:1,b:[[0,0,8,8,5],[11,-17,7,4,3],[17,9,4,8,3],[6,17,3,3,1.4],[9,19,2,2,1.2],[25,-7,3,6,2],[23,19,8,3,3]]},
{n:'เมืองทรายร้อน',sky:'#86b7e3',g:'#c2a173',w:'#dbb57f',l:.7,sand:1,b:[[0,0,6,10,5],[13,-15,9,4,4.5],[17,11,3,9,4],[7,19,2.4,2.4,1.5],[24,-5,2,8,3.5],[9,-7,2,2,1.2],[27,20,7,3,4]]}];
let save={c:0,o:[0]};try{const s=JSON.parse(localStorage.getItem('sl'));if(s&&s.o)save=s}catch(e){}
save=Object.assign({sk:[0],cur:0,rp:0,xp:0,kl:0,wn:0,gm:0,done:[],med:0},save);
const SK=[['ดำด้าน',0,'#1b1f22','#fff3b0'],['น้ำแข็ง',150,'#3aa8d8','#8fe9ff','#ffffff'],['เพลิง',250,'#b9361f','#ff8a2a','#ffc21f'],['พรางป่า',300,'#4f6b3a','#b8ff7a','#26331c'],['ทองคำ',600,'#d4a82c','#ffe14d','#fff2b0']],RK=['Bronze','Silver','Gold','Platinum','Diamond'],MS=[['กำจัด 25 คน','kl',25,150],['ชนะ 3 เกม','wn',3,200],['ลงแข่ง 5 เกม','gm',5,100]],MD=['ปะทะ 30 แต้ม','ชิงธง','สนามฝึกยิง'];
const rank=()=>RK[Math.min(4,save.rp/100|0)];let md=0,shots=0,hits=0,walk=0,flash,noise;
function amb(v){if(!AC)return;if(!noise){const b=AC.createBuffer(1,AC.sampleRate*2,AC.sampleRate),d=b.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;const n=AC.createBufferSource(),l=AC.createBiquadFilter();noise=AC.createGain();n.buffer=b;n.loop=true;l.type='lowpass';l.frequency.value=600;n.connect(l).connect(noise).connect(AC.destination);n.start()}noise.gain.value=v}
const keep=()=>{try{localStorage.setItem('sl',JSON.stringify(save))}catch(e){}};
let pc=0,pg=0,pm=5,AC,rain;
function decorate(){const glow=(w,h,d,c,x,y,z)=>{const m=new T.Mesh(new T.BoxGeometry(w,h,d),new T.MeshBasicMaterial({color:c}));m.position.set(x,y,z);S.add(m)};
box(7,3,7,'#b23a55',0,6.5,0);box(8.6,.4,8.6,'#d9506a',0,8.2,0);box(5,1.2,5,'#8a2f45',0,9,0);box(.25,7,.25,'#8b939a',0,13,0);
const ring=new T.Mesh(new T.TorusGeometry(2.2,.18,8,32),new T.MeshBasicMaterial({color:'#ffb347'}));ring.position.y=11.8;S.add(ring);
for(const s of[-1,1]){for(const i of[-2,0,2]){glow(1.1,.8,.1,'#ffd58a',i,3,4.06*s);glow(.1,.8,1.1,'#7ff0e0',4.06*s,3,i);glow(1,1,.1,'#7ff0e0',i,6.6,3.56*s);glow(.1,1,1,'#ffd58a',3.56*s,6.6,i)}
glow(.2,.2,30,'#ff4fa3',39.4*s,4,0);glow(40,.2,.2,'#39e6d0',0,4,29.4*s);for(const z of[-20,-6,14])box(2.5,1.4,4,'#3f7a45',39*s,6.6,z)}
for(let i=0;i<28;i++){const s=i<14?1:-1,h=9+i*37%23,x=-52+i%14*8,z=s*(38+i*13%12);box(5,h,5,i%3?'#33434f':'#465663',x,h/2,z);for(let y=7;y<h;y+=4)glow(3,.35,.1,i%4?'#e8b870':'#ff6fae',x,y,z-s*2.56)}
for(let i=0;i<18;i++)box(1+i%3,.02,1+i*7%4,'#557f8c',i*29%70-35,.01,i*17%52-26);
const p=[];for(let i=0;i<700;i++)p.push(Math.random()*80-40,Math.random()*40,Math.random()*60-30);const g=new T.BufferGeometry();g.setAttribute('position',new T.Float32BufferAttribute(p,3));rain=new T.Points(g,new T.PointsMaterial({color:'#c4dde8',size:.08}));S.add(rain)}
function beep(f,d=.08,type='square',vol=.06,end=f/3){if(!AC)return;const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime;o.type=type;o.frequency.setValueAtTime(f,t);o.frequency.exponentialRampToValueAtTime(end,t+d);g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g).connect(AC.destination);o.start();o.stop(t+d)}
let tab='',left=0;
function menu(){amb(0);const st=$('gl')?$('gl').scrollTop:0;
const row=(a,sel,key,label)=>a.map((o,i)=>`<button class="${i==sel?'on':''}" data-${key}="${i}">${label(o,i)}</button>`).join('');
S=new T.Scene();S.background=new T.Color('#24384a');S.add(new T.HemisphereLight('#ffffff','#304050',1));const base=new T.Mesh(new T.CylinderGeometry(1.1,1.3,.2,32),mat('#f2c14e'));base.position.y=-.1;S.add(base);const me3=body(0,pc);me3.bar.visible=false;me3.rotation.y=.45;
cam.position.set(0,1.4,4.2);cam.rotation.set(-.08,0,0);cam.fov=60;cam.updateProjectionMatrix();
$('g').classList.add('lobby');$('m').className='lb';$('m').style.display='block';
const panel=tab=='s'?SK.map((k,i)=>`<button class="${i==save.cur?'on':''}" data-skin="${i}" style="background:${k[2]}">${k[0]}${save.sk.includes(i)?'':' 🔒'+k[1]}</button>`).join(''):tab=='m'?`<p>ซีซัน 1: Battle Pass ระดับ ${save.xp/200|0}<br>XP ${save.xp%200}/200 (เลื่อนระดับ +50 เหรียญ)</p>`+MS.map(m=>`<p>${m[0]}: ${Math.min(save[m[1]],m[2])}/${m[2]} ${save.done.includes(m[1])?'✅':'(+'+m[3]+')'}</p>`).join(''):tab=='c'?row(C,pc,'c',o=>o.n+'<br><small>'+o.i+'</small>'):tab=='w'?row(G,pg,'w',(o,i)=>o.n+(save.o.includes(i)?'':' 🔒'+o.cost)+'<br><small>แรง '+o.d+' | แม็ก '+o.mag+'</small>'):tab=='p'?row(MP,pm,'p',o=>o.n):tab=='h'?'<p>ปะทะให้ถึง 30 แต้ม หรือชิงธงครบ 3 ครั้ง หรือมีแต้มมากกว่าเมื่อครบ 10 นาที</p><p>WASD เดิน, Space โดด, C หมอบ, คลิกยิง, คลิกขวาส่อง, R โหลด, Q สกิล, E กระเป๋า, G ระเบิด, F ไอวอล</p>':'';
$('m').innerHTML=`<div class="top"><b>แนวรบเงา<br><small>${rank()} ${save.rp} RP</small></b><b>🪙 ${save.c} &nbsp; ยา ${save.med||0}</b></div>
<div class="side"><button data-tab="c">👤 ตัวละคร</button><button data-tab="w">🔫 คลังปืน ${save.o.length}/${G.length}</button><button data-tab="p">🗺️ แผนที่</button><button data-tab="s">🎨 สกินปืน</button><button data-tab="m">🎯 ภารกิจ</button><button data-tab="h">❔ วิธีเล่น</button></div>
${panel?`<div class="panel" id="gl">${panel}</div>`:''}
<div class="start">${row(MD,md,'md',o=>o)}<br><small>${C[pc].n} | ${G[pg].n}<br>${MP[pm].n} </small><button class="go" id="play">เริ่มเกม</button></div>`;
if($('gl'))$('gl').scrollTop=st}
$('m').onclick=e=>{const b=e.target.closest('button');if(!b)return;const d=b.dataset;
if(d.eq){pg=+d.eq;me.g=pg;me.ammo=0;me.re=G[pg].re;model();resume();return}
if(d.med){if(save.med>0&&me.hp<100&&!me.dead){save.med--;me.hp=Math.min(100,me.hp+50);keep()}resume();return}
if(b.id=='resume'){resume();return}
if(d.tab)tab=tab==d.tab?'':d.tab;if(d.md)md=+d.md;if(d.skin){const i=+d.skin;if(!save.sk.includes(i)&&save.c>=SK[i][1]){save.c-=SK[i][1];save.sk.push(i)}if(save.sk.includes(i))save.cur=i;keep()}if(b.id=='quit'){menu();return}if(d.c)pc=+d.c;if(d.p)pm=+d.p;if(d.w){const i=+d.w;if(!save.o.includes(i)&&save.c>=G[i].cost){save.c-=G[i].cost;save.o.push(i);keep();beep(600,.2,'sine',.1,1200)}if(save.o.includes(i))pg=i}
if(b.id=='play'){start();return}if(b.id=='back')$('m').scrollTop=0;menu()};
const R=new T.WebGLRenderer({antialias:false});$('g').prepend(R.domElement);
const cam=new T.PerspectiveCamera(75,1,.1,200);cam.rotation.order='YXZ';
let S,W,U=[],F,me,score,fx,on=false,k={},yaw=0,pitch=0,zoom=false,jx=0,jy=0,nt=0,red=0,gun;
const note=s=>{$('n').textContent=s;nt=150};
function model(){if(gun)cam.remove(gun);gun=new T.Group();cam.add(gun);const n=G[pg].k;box(.09,.12,[.6,.4,.7,.9,.8][n],'#1b1f22',.22,-.2,-.6,gun);box(.07,.18,.09,'#333a3f',.22,-.33,-.45,gun);const k=SK[save.cur];gun.children[0].material.color.set(k[2]);if(k[4])for(const z of[-.45,-.6,-.75])box(.095,.125,.04,k[4],.22,-.2,z,gun);box(.05,.05,.45,'#2a2f33',.22,-.18,-1.1,gun);box(.11,.17,.24,k[2],.22,-.24,-.28,gun);box(.05,.06,.2,'#11161a',.22,-.11,-.62,gun);box(.12,.09,.13,'#2b3a44',.21,-.29,-.82,gun);box(.11,.11,.5,'#38505e',.1,-.38,-.6,gun).rotation.y=-.35;box(.12,.12,.4,'#38505e',.3,-.38,-.25,gun);mag=box(.07,.22,.11,'#1c2024',.22,-.38,-.62,gun);hnd=box(.11,.1,.14,'#6b4128',.19,-.47,-.62,gun);flash=box(.14,.14,.14,'#000',.22,-.18,-1.36,gun);flash.material.emissive.set('#ffc34d');flash.visible=false}
function bag(){on=false;k={};jx=jy=0;document.exitPointerLock&&document.exitPointerLock();$('m').innerHTML=`<h2>กระเป๋า</h2><p><button data-med="1">ชุดปฐมพยาบาล x${save.med||0} (+50 เลือด)</button> <button class="go" id="resume">กลับเข้าเกม</button> <button id="quit">ออกไปล็อบบี้</button></p><p>ปืนที่มี แตะเพื่อสลับ</p>${save.o.map(i=>`<button class="${i==pg?'on':''}" data-eq="${i}">${G[i].n}</button>`).join('')}`;$('m').style.display='block'}
function resume(){$('m').style.display='none';on=true}
let drops=[],dt=0,crouch=false;
function airdrop(){if(--dt<=0){dt=1200;let x,z,i=0;do{x=Math.random()*50-25;z=Math.random()*44-22}while(i++<40&&W.some(b=>x>b.min.x-1.5&&x<b.max.x+1.5&&z>b.min.z-1.5&&z<b.max.z+1.5));const g=new T.Group();box(1.2,1,1.2,'#d9822b',0,.5,0,g);box(.1,30,.1,'#ff5a3d',0,16,0,g);const c=new T.Mesh(new T.SphereGeometry(1.4,10,6,0,6.3,0,1.6),mat('#f4f4f4'));c.position.y=3;g.add(c);g.position.set(x,30,z);S.add(g);drops.push({g,c});note('แอร์ดรอปกำลังตกจากฟ้า!');beep(300,.8,'sine',.1,700)}
for(const d of drops){const p=d.g.position;if(p.y>0){p.y=Math.max(0,p.y-.07);if(!p.y)d.c.visible=false}else if(!me.dead&&me.p.distanceTo(p)<1.8){d.gone=1;S.remove(d.g);loot()}}drops=drops.filter(d=>!d.gone)}
function loot(){const r=Math.random(),left=G.map((g,i)=>i).filter(i=>!save.o.includes(i));if(r<.5&&left.length){const i=left[Math.random()*left.length|0];save.o.push(i);note('ได้ปืนใหม่: '+G[i].n+' (ดูในกระเป๋า)')}else if(r<.8){save.med=(save.med||0)+1;note('ได้ชุดปฐมพยาบาล')}else{save.c+=60;note('ได้ 60 เหรียญ')}me.ammo=G[me.g].mag;keep();beep(700,.3,'sine',.12,1400)}
const mat=c=>new T.MeshLambertMaterial({color:c});
function box(w,h,d,c,x,y,z,p){const m=new T.Mesh(new T.BoxGeometry(w,h,d),mat(c));m.position.set(x,y,z);(p||S).add(m);return m}
let TC,mag,hnd;
function skin(m,rx,ry,brick){if(!TC){TC=[0,1].map(b=>{const c=document.createElement('canvas');c.width=c.height=256;const x=c.getContext('2d');x.fillStyle='#e8e8e8';x.fillRect(0,0,256,256);for(let i=0;i<5000;i++){const v=150+Math.random()*105|0;x.fillStyle=`rgba(${v},${v},${v},.6)`;const r=1+Math.random()*(i<60?18:3);x.fillRect(Math.random()*256,Math.random()*256,r,r)}
x.strokeStyle='#0004';x.lineWidth=3;if(b)for(let y=0;y<256;y+=42)for(let i=-64;i<256;i+=96)x.strokeRect(i+(y/42%2)*48,y,96,42);else for(let i=0;i<9;i++){x.beginPath();let px=Math.random()*256,py=Math.random()*256;x.moveTo(px,py);for(let j=0;j<5;j++)x.lineTo(px+=Math.random()*30-15,py+=Math.random()*25);x.stroke()}return c})}
const t=new T.CanvasTexture(TC[brick]);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(Math.max(1,rx/4),Math.max(1,ry/4));m.material.map=t}
function build(){const M=MP[pm];S=new T.Scene();S.background=new T.Color(M.sky);S.fog=new T.Fog(M.sky,30,pm==3?70:110);
S.add(new T.HemisphereLight('#ffffff','#56604a',M.l));const sun=new T.DirectionalLight('#fff2d0',M.l*.6);sun.position.set(25,35,12);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);Object.assign(sun.shadow.camera,{left:-45,right:45,top:45,bottom:-45});sun.shadow.bias=-.002;sun.intensity=M.l;S.add(sun);S.add(cam);
skin(box(80,1,60,M.g,0,-.5,0),80,60,0);W=[];
const wall=(x,z,w,d,h,tree)=>{const wm=box(w,h,d,M.neon&&h<6?['#a8485a','#3e7c78','#8a6f55','#6a5580'][Math.abs(x*7+z*3|0)%4]:M.w,x,h/2,z);skin(wm,Math.max(w,d),h,M.sand&&h>2?0:1);
if(h>=3&&h<6&&!M.tree){box(w+.3,.25,d+.3,'#8d6c49',x,h,z);const along=w>=d,L=along?w:d;for(let i=-L/2+1.3;i<L/2-.8;i+=2.6)for(const s of[-1,1]){const px=along?x+i:x+s*(w/2+.03),pz=along?z+s*(d/2+.03):z+i;box(along?1:.06,.9,along?.06:1,'#2a3238',px,h*.65,pz);box(along?1.2:.1,.1,along?.1:1.2,'#8d6c49',px,h*.65-.5,pz)}}if(tree&&h>5){const c=new T.Mesh(new T.ConeGeometry(3,6,7),mat('#24452c'));c.position.set(x,h+1,z);S.add(c)}W.push(new T.Box3(V(x-w/2,0,z-d/2),V(x+w/2,h,z+d/2)))};
wall(0,-30,80,1,6);wall(0,30,80,1,6);wall(-40,0,1,60,6);wall(40,0,1,60,6);
for(const[x,z,w,d,h]of M.b){wall(x,z,w,d,h,M.tree);if(x||z)wall(-x,-z,w,d,h,M.tree);if(pm==3){for(const s of[1,-1])box(.4,.4,.4,'#000',x*s,h+.4,z*s).material.emissive.set('#ffd36b')}}rain=null;if(M.neon)decorate()}
function body(t,c){const g=new T.Group(),col=t?'#c8453c':'#2463a8',big=c==1?1.25:1;box(.3,.7,.3,'#1d2a31',-.18,.35,0,g);box(.3,.7,.3,'#1d2a31',.18,.35,0,g);box(.75*big,.75,.4*big,col,0,1.08,0,g);box(.4,.38,.4,'#e0b490',0,1.66,0,g);box(.48,.18,.48,C[c].h,0,1.93,0,g);box(.1,.12,.9,'#111111',.25,1.2,.5,g);if(c==3)box(.3,.3,.05,'#ffffff',0,1.15,-.23,g);const s=new T.Sprite(new T.SpriteMaterial({color:t?'#ff4a3d':'#4cdd5a'}));s.position.y=2.3;s.scale.set(1,.12,1);g.add(s);g.bar=s;for(const x of[-.48,.48])box(.24,.22,.46,C[c].h,x,1.38,0,g);box(.32,.11,.05,'#5fe8ff',0,1.7,.22,g);S.add(g);return g}
function spawn(u){u.p=V(u.t?36:-36,0,(Math.random()<.5?-1:1)*(5+Math.random()*16));u.vy=0;u.hp=C[u.c].hp;u.ammo=G[u.g].mag;u.cd=30;u.re=u.dead=u.act=u.det=0;u.safe=100;u.hurt=999;u.dir=u.t?-1.57:1.57;if(u==me){yaw=u.t?1.57:-1.57;pitch=0}}
function start(){$('g').classList.remove('lobby');$('m').className='';left=36000;AC=AC||new(window.AudioContext||window.webkitAudioContext)();AC.resume();build();U=[];score=[0,0];fx=[];
for(let i=0;i<10;i++){const u={t:i<5?0:1,c:i?(i+pc)%4:pc,g:i?[0,1,0,2,0][i%5]:pg,name:i?(i<5?'ฟ้า ':'แดง ')+(i%5+1):'คุณ',k:0,d:0,f:0,r:0,sk:0,a:0,role:i%5};if(md==2&&i&&i<5)continue;if(i)u.m=body(u.t,u.c);else me=u;spawn(u);if(md==2&&i){u.h=V(-28+(i-5)*3,0,(i-7)*4);u.p.copy(u.h);u.safe=0;u.m.position.copy(u.p);u.m.rotation.y=-1.57}U.push(u)}shots=hits=0;ncd=0;bombs=[];icd=0;ices=[];$('feed').textContent='';arena();
for(const[x,z]of[[-20,7],[20,-7],[4,22],[-4,-22]]){const b=new T.Mesh(new T.CylinderGeometry(.55,.55,1.3,14),mat(x<0?'#3d6b45':'#3a5f86'));b.position.set(x,.65,z);S.add(b);W.push(new T.Box3(V(x-.55,0,z-.55),V(x+.55,1.3,z+.55)))}
if(MP[pm].sand)for(let i=0;i<16;i++){const s=i%2?1:-1,x=-42+(i>>1)*12,z=s*35;box(8,6+i*5%7,6,i%3?'#d8b27c':'#c79c68',x,(6+i*5%7)/2,z+s*4);const p=new T.Mesh(new T.CylinderGeometry(.2,.35,9,6),mat('#7a5a38'));p.position.set(x+6,4.5,z);S.add(p);for(let j=0;j<6;j++){const l=box(3,.08,.6,'#4f7d35',x+6,9,z);l.rotation.set(0,j,-.35);l.translateX(1.3)}}
S.traverse(o=>{if(o.isMesh)o.castShadow=o.receiveShadow=true});
for(const u of U)if(u.m){const t=new T.Sprite(new T.SpriteMaterial({map:tag(u.name,u.t?'#8a2420':'#14608a')}));t.position.y=2.65;t.scale.set(1.3,.32,1);u.m.add(t)}amb(MP[pm].neon?.05:.015);
F=[0,1].map(t=>{const g=new T.Group();box(.15,3,.15,'#dddddd',0,1.5,0,g);box(1.3,.8,.08,t?'#ff5044':'#3d9bff',.7,2.6,0,g);S.add(g);const home=V(t?35:-35,0,0);box(3,.1,3,t?'#c8453c':'#2463a8',home.x,.05,0);return{t,m:g,home,p:home.clone(),by:null,wait:0}});
model();drops=[];dt=600;crouch=false;
on=true;zoom=false;k={};$('m').style.display='none';F.forEach(f=>f.m.visible=md==1);note(md==1?'บุกไปชิงธงฝั่งแดง!':md?'ยิงเป้าเพื่อฝึกความแม่น':'ทีมแรกที่ได้ 30 แต้มชนะ')}
const eye=u=>V(u.p.x,u.p.y+(u==me&&crouch?1.1:1.65),u.p.z);
function wallDist(ray){let d=200;const h=V(0,0,0);for(const b of W)if(ray.intersectBox(b,h))d=Math.min(d,h.distanceTo(ray.origin));return d}
function sees(a,b){const o=eye(a),v=eye(b).sub(o),l=v.length();return wallDist(new T.Ray(o,v.normalize()))>l}
function line(a,b,c){const l=new T.Line(new T.BufferGeometry().setFromPoints([a,b]),new T.LineBasicMaterial({color:c}));S.add(l);fx.push({m:l,t:5})}
function spark(p,c){for(let i=0;i<6;i++){const m=box(.12,.12,.12,c,p.x,p.y,p.z);fx.push({m,t:20,v:V(Math.random()-.5,Math.random(),Math.random()-.5).multiplyScalar(.2)})}}
function fire(u,aim){const g=G[u.g];if(u.re||u.cd>0)return;if(!u.ammo){u.re=g.re;return}u.ammo--;u.cd=g.rate;u.safe=0;if(u==me){shots+=g.p;pitch+=[.008,.005,.03,.045,.007][g.k];gun.rotation.x=.15;flash.visible=true}
const far=u.p.distanceTo(me.p);if(far<30)beep([220,330,110,160,180][g.k],g.k==2||g.k==3?.2:.07,'sawtooth',u==me?.08:.03*(1-far/30));
for(let n=0;n<g.p&&on;n++){const sp=u==me&&zoom?g.sp*.4:g.sp,d=aim.clone();d.x+=(Math.random()-.5)*sp*2;d.y+=(Math.random()-.5)*sp*2;d.z+=(Math.random()-.5)*sp*2;
const ray=new T.Ray(eye(u),d.normalize()),h=V(0,0,0);let best=wallDist(ray),hit,head;
for(const e of U){if(e.t==u.t||e.dead||e.safe)continue;for(const[y,r,hd]of[[1.7,.28,1],[1.05,.5,0],[.4,.4,0]])if(ray.intersectSphere(new T.Sphere(V(e.p.x,e.p.y+y*(e==me&&crouch?.65:1),e.p.z),r),h)){const l=h.distanceTo(ray.origin);if(l<best){best=l;hit=e;head=hd}}}
const to=ray.at(best,V(0,0,0));line(ray.at(1,V(0,0,0)).add(V(0,-.25,0)),to,u==me?SK[save.cur][3]:'#fff3b0');if(!hit){continue}spark(to,'#ff6a3d');
let dmg=g.d*(head?2:1)*(u==me?1:.4);if(hit.c==1&&hit.act)dmg*=.3;hit.hp-=dmg;(hit.hs=hit.hs||new Set()).add(u);if(u==me){hits++;pop(to,dmg,head)}hit.hurt=0;if(hit==me){red=.4;beep(90,.1)}if(u==me)beep(head?1400:900,.04,'sine',.08);
if(hit.hp<=0)kill(u,hit,head)}if(u==me)gun.position.z=.08}
function kill(u,v,head){v.dead=200;{const d=document.createElement('p');d.textContent=u.name+' ︻╦╤─ '+v.name;d.style.background=u.t?'#8a2420cc':'#14608acc';$('feed').append(d);setTimeout(()=>d.remove(),4000)}v.d++;u.k++;if(v.hs)v.hs.forEach(o=>o!=u&&o.a++);v.hs=null;if(v.m)v.m.visible=false;for(const f of F)if(f.by==v){f.by=null;f.p.copy(v.p).setY(0);f.wait=600;note('ธงตกพื้น!')}
if(!md){score[u.t]++;if(score[u.t]>=30){end();return}}if(u==me&&md<2){save.c+=10;save.kl++;keep();note((head?'ยิงหัว! ':'กำจัดได้ ')+'+10 เหรียญ')}if(v==me){note('คุณถูก '+u.name+' กำจัด');zoom=false}}
function skill(u){if(u.dead||u.sk>0)return;u.sk=900;u.act=240;if(u.c==3){for(const a of U)if(a.t==u.t&&!a.dead&&a.p.distanceTo(u.p)<12){a.hp=Math.min(C[a.c].hp,a.hp+60);spark(eye(a),'#6dff8a')}}if(u==me){beep(u.c==2?1200:400,.3,'sine',.1,900);note('ใช้สกิล'+C[u.c].n)}}
function lock(d){let best,a=.2;for(const e of U){if(e.t==me.t||e.dead)continue;const v=eye(e);v.y-=.5;v.sub(eye(me)).normalize();const g=d.angleTo(v);if(g<a&&sees(me,e)){a=g;best=v}}return best}
function move(u,dx,dz,jump){const p=u.p,bl=()=>W.some(b=>p.x+.4>b.min.x&&p.x-.4<b.max.x&&p.z+.4>b.min.z&&p.z-.4<b.max.z&&p.y<b.max.y-.05);
let hit=false;p.x+=dx;if(bl()){p.x-=dx;hit=true}p.z+=dz;if(bl()){p.z-=dz;hit=true}
let fl=0;for(const b of W)if(p.x+.3>b.min.x&&p.x-.3<b.max.x&&p.z+.3>b.min.z&&p.z-.3<b.max.z&&p.y>=b.max.y-.05)fl=Math.max(fl,b.max.y);
if(jump&&p.y<=fl+.01)u.vy=.17;u.vy-=.008;p.y+=u.vy;if(p.y<fl){p.y=fl;u.vy=0}return hit}
function flags(){for(const f of F){if(f.by){f.p.copy(f.by.p);const own=F[f.by.t];
 if(f.by.p.distanceTo(own.home)<2.2&&!own.by&&own.p.equals(own.home)){const u=f.by;score[u.t]++;u.f++;f.by=null;f.p.copy(f.home);if(u==me){save.c+=40;keep()}note((u.t?'ทีมแดง':'ทีมฟ้า')+'ทำคะแนน! โดย '+u.name);beep(500,.5,'triangle',.15,1500);if(score[u.t]>=GOAL)end()}}
else{const home=f.p.equals(f.home);for(const u of U){if(u.dead||u.p.distanceTo(f.p)>1.8)continue;if(u.t!=f.t){f.by=u;note(u.name+' ชิงธง'+(f.t?'แดง':'ฟ้า'));beep(800,.25,'square',.07,400);break}if(!home){f.p.copy(f.home);u.r++;note(u.name+' เก็บธงคืนได้');break}}
 if(!f.by&&!f.p.equals(f.home)&&--f.wait<=0){f.p.copy(f.home);note('ธงกลับฐานแล้ว')}}
f.m.position.copy(f.p);f.m.visible=f.by!=me}}
function end(){on=false;document.exitPointerLock&&document.exitPointerLock();const win=score[0]>score[1],bonus=win?60:20;save.c+=bonus;amb(0);const lv=save.xp/200|0;save.rp=Math.max(0,save.rp+(win?30:score[0]==score[1]?0:-15));save.xp+=80+me.k*10+(win?70:0);save.gm++;if(win)save.wn++;save.c+=((save.xp/200|0)-lv)*50;for(const q of MS)if(save[q[1]]>=q[2]&&!save.done.includes(q[1])){save.done.push(q[1]);save.c+=q[3]}keep();beep(win?400:300,.9,'triangle',.2,win?1600:80);
const pts=u=>u.k*100+u.f*500+u.r*150+u.a*50-u.d*20,a=[...U].sort((x,y)=>pts(y)-pts(x)),m=a[0];
$('m').innerHTML=`<h2 style="color:${win?'#ffe08a':'#ff9b90'}">${win?'ชนะ!':score[0]==score[1]?'เสมอ':'แพ้'} ${score[0]} : ${score[1]}</h2><p>MVP: <b>${m.name}</b> (${C[m.c].n}) ${pts(m)} แต้ม</p><p>โบนัส +${bonus} เหรียญ | แรงก์ ${rank()} ${save.rp} RP</p><table><tr><th>ผู้เล่น<th>ฆ่า<th>ตาย<th>ช่วย<th>ธง<th>คืนธง<th>แต้ม</tr>${a.map(u=>`<tr style="color:${u==me?'#ffe08a':u.t?'#ff9b90':'#8cc8ff'}"><td>${u.name}<td>${u.k}<td>${u.d}<td>${u.a}<td>${u.f}<td>${u.r}<td>${pts(u)}</tr>`).join('')}</table><button class="go" id="back">กลับเมนู</button>`;$('m').style.display='block';$('m').scrollTop=0}
function step(){if(!on)return;if(--nt==0)$('n').textContent='';red*=.9;$('red').style.opacity=red;
for(const u of U){if(!on)return;if(u.sk>0)u.sk--;if(u.dead){if(!--u.dead){spawn(u);if(u.m){u.m.visible=true;if(md==2){u.p.copy(u.h);u.safe=0;u.m.bar.scale.x=1}}}continue}
if(u.cd>0)u.cd--;if(u.safe>0)u.safe--;if(u.act>0)u.act--;if(u.re&&!--u.re)u.ammo=G[u.g].mag;if(++u.hurt>300&&u.hp<C[u.c].hp)u.hp=Math.min(C[u.c].hp,u.hp+.3);
const sp=C[u.c].v*(u.c==0&&u.act?1.6:1);
if(u==me){let f=(k.KeyW?1:0)-(k.KeyS?1:0)-jy,r=(k.KeyD?1:0)-(k.KeyA?1:0)+jx;const v=(zoom||crouch?sp/2:sp)/Math.max(1,Math.hypot(f,r)),s=Math.sin(yaw),c=Math.cos(yaw);
 move(u,(-s*f+c*r)*v,(-c*f-s*r)*v,k.Space);cam.rotation.set(pitch,yaw,0);if((f||r)&&u.vy>-.02&&u.vy<=0&&++walk%18==0)beep(90,.05,'triangle',.07);cam.position.copy(eye(u));if(k.KeyQ)skill(u);
 if(k.fire){const d=V(0,0,0);cam.getWorldDirection(d);const t=lock(d);if(t)d.lerp(t,.7).normalize();fire(u,d)}if(k.KeyR&&!u.re&&u.ammo<G[u.g].mag)u.re=G[u.g].re}
else if(md<2){let e,d=36;for(const o of U)if(o.t!=u.t&&!o.dead){const l=o.p.distanceTo(u.p);if(l<d&&sees(u,o)){d=l;e=o}}
 const own=F[u.t],foe=F[1-u.t];let goal=foe.p;if(foe.by==u)goal=own.home;else if(!own.p.equals(own.home)&&u.role<3)goal=own.p;else if(u.role==4)goal=V(own.home.x*.8,0,0);
 if(md==0){let l=999;for(const o of U)if(o.t!=u.t&&!o.dead&&o.p.distanceTo(u.p)<l){l=o.p.distanceTo(u.p);goal=o.p}}let dir=Math.atan2(goal.x-u.p.x,goal.z-u.p.z);if(u.det>0){u.det--;dir=u.way}
 if(move(u,Math.sin(dir)*sp*.65,Math.cos(dir)*sp*.65,Math.random()<.01)){u.way=dir+(Math.random()<.5?1.5:-1.5);u.det=25+Math.random()*50}
 u.dir=dir;if(e){u.dir=Math.atan2(e.p.x-u.p.x,e.p.z-u.p.z);if(u.hp<C[u.c].hp*.7)skill(u);if(Math.random()<.05){const a=eye(e);a.y-=.4;a.x+=(Math.random()-.5)*2;a.z+=(Math.random()-.5)*2;fire(u,a.sub(eye(u)).normalize())}}
 u.m.bar.scale.x=Math.max(.01,u.hp/C[u.c].hp);u.m.position.copy(u.p);u.m.rotation.y=u.dir;0}}
if(!on)return;if(md<2&&--left<=0){end();return}airdrop();if(!on)return;if(md==1)flags();
for(const f of fx){f.t--;if(f.v){f.m.position.add(f.v);f.v.y-=.012}if(f.t<=0){S.remove(f.m);f.m.geometry.dispose();f.m.material.dispose()}}fx=fx.filter(f=>f.t>0);
if(rain){rain.position.y-=.35;if(rain.position.y<-20)rain.position.y=0}
const aim=V(0,0,0);cam.getWorldDirection(aim);$('x').style.color=lock(aim)?'#ff4a3d':'#fff';
gun.position.z*=.8;gun.rotation.x*=.85;const rl=me.re?Math.sin(Math.PI*(1-me.re/G[pg].re)):0;mag.position.y=-.38-rl*.3;hnd.position.set(.19-rl*.2,-.47-rl*.3,-.62);gun.rotation.z=rl*.4;gun.position.y+=((me.re?-.14:0)-gun.position.y)*.2;if(G[pg].rate-me.cd>2)flash.visible=false;
if(md==2){for(const u of U)if(u!=me&&!u.dead)u.m.bar.scale.x=Math.max(.01,u.hp/100)}
const m=$('mm').getContext('2d'),dot=(p,c,r=4)=>{m.fillStyle=c;m.fillRect((p.x+40)*1.6-r/2,(p.z+30)*1.6-r/2,r,r)},spy=U.some(u=>u.t==me.t&&u.c==2&&u.act);
m.clearRect(0,0,128,96);m.fillStyle='#8899a0';for(const b of W)m.fillRect((b.min.x+40)*1.6,(b.min.z+30)*1.6,(b.max.x-b.min.x)*1.6,(b.max.z-b.min.z)*1.6);
for(const u of U)if(!u.dead&&(u.t==me.t||spy||md==2||u.cd>0&&!u.safe))dot(u.p,u==me?'#ffe14d':u.t?'#ff4a3d':'#4db2ff',u==me?6:4);if(md==1)F.forEach(f=>dot(f.p,f.t?'#f0a':'#0ff',7));const fov=zoom?G[pg].z:75;if(cam.fov!=fov){cam.fov=fov;cam.updateProjectionMatrix()}
const h=Math.ceil(Math.max(0,me.hp)),bar=$('hp').firstChild;bar.style.width=h+'%';bar.style.background=h>60?'#2e9e44':h>30?'#c98a12':'#c8332b';$('hp').lastChild.textContent='เลือด '+h+' / 100';
const mine=Math.max(0,me.t),cell=(t,v,c='')=>`<span style="${c}"><small>${t}</small>${v}</span>`,tm=Math.floor(left/3600)+':'+String(Math.floor(left/60)%60).padStart(2,'0');
const H=md==2?cell('ความแม่น',(shots?Math.min(100,Math.round(hits/shots*100)):0)+'%')+cell('โดน / ยิง',hits+' / '+shots):cell('ฆ่าของคุณ',me.k)+cell(U.filter(u=>!u.t).map(u=>u.dead?'💀':'🪖').join(''),score[0],'background:#14608acc')+cell(U.filter(u=>u.t).map(u=>u.dead?'💀':'🪖').join(''),score[1],'background:#8a2420cc')+cell('เหลือเวลา',tm);if(H!=$('hud').dataset.h){$('hud').dataset.h=H;$('hud').innerHTML=H}
$('wp').innerHTML=`<small>${G[pg].n}</small><br><b>${me.re?'โหลด…':me.ammo}</b> / ${G[pg].mag}`;
$('bq').textContent=me.sk?Math.ceil(me.sk/60):'⚡';$('bg').textContent=ncd?Math.ceil(ncd/60):'💣';nades()}
let ncd=0,bombs=[];
function pop(p,t,head){const v=p.clone().project(cam),d=document.createElement('div');if(v.z>1)return;d.textContent=Math.round(t);d.style.cssText=`left:${(v.x+1)*50}%;top:${(1-v.y)*50-4}%;font:800 20px system-ui;color:${head?'#ff5a3d':'#ffd23f'};text-shadow:0 1px 3px #000;pointer-events:none`;$('g').append(d);setTimeout(()=>d.remove(),600)}
function toss(){if(!on||ncd||me.dead)return;ncd=480;const v=V(0,0,0);cam.getWorldDirection(v);v.multiplyScalar(.34);v.y+=.12;const m=box(.25,.25,.25,'#3f7a45',0,0,0);m.position.copy(eye(me));bombs.push({m,v,t:70})}
let icd=0,ices=[];
function ice(){if(!on||icd||me.dead)return;const ax=Math.abs(Math.sin(yaw))>Math.abs(Math.cos(yaw)),x=me.p.x-Math.sin(yaw)*2.2,z=me.p.z-Math.cos(yaw)*2.2,w=ax?.4:3.2,d=ax?3.2:.4;
if(U.some(u=>!u.dead&&Math.abs(u.p.x-x)<w/2+.4&&Math.abs(u.p.z-z)<d/2+.4)){note('มีคนขวางอยู่ วางไอวอลไม่ได้');return}
const m=box(w,2.1,d,'#9fe4ff',x,1.05,z);m.material.transparent=true;m.material.opacity=.75;const b=new T.Box3(V(x-w/2,0,z-d/2),V(x+w/2,2.1,z+d/2));W.push(b);ices.push({m,b,t:600});icd=360;beep(1500,.25,'triangle',.15,300)}
function nades(){if(icd)icd--;for(const i of ices)if(--i.t<=0){S.remove(i.m);W.splice(W.indexOf(i.b),1);spark(i.m.position,'#9fe4ff')}ices=ices.filter(i=>i.t>0);$('bw').textContent=icd?Math.ceil(icd/60):'🧊';if(ncd)ncd--;for(const n of bombs){const p=n.m.position;p.add(n.v);n.v.y-=.012;if(p.y<.15){p.y=.15;n.v.multiplyScalar(.5);n.v.y*=-1}if(W.some(b=>b.containsPoint(p))){p.sub(n.v);n.v.set(0,0,0)}
if(--n.t<=0){S.remove(n.m);beep(120,.6,'sawtooth',.25,30);for(let i=0;i<4;i++)spark(p,'#ff9b2a');for(const e of U){if(!on)break;const d=e.p.distanceTo(p);if(e.t!=me.t&&!e.dead&&!e.safe&&d<6){const dmg=110*(1-d/7)*(e.c==1&&e.act?.3:1);e.hp-=dmg;pop(eye(e),dmg);if(e.hp<=0)kill(me,e)}}}}bombs=bombs.filter(n=>n.t>0)}
function tag(text,c,w,h){const cv=document.createElement('canvas');cv.width=256;cv.height=64;const x=cv.getContext('2d');x.fillStyle=c;x.fillRect(0,0,256,64);x.fillStyle='#fff';x.font='bold 36px system-ui';x.textAlign='center';x.textBaseline='middle';x.fillText(text,128,34,240);return new T.CanvasTexture(cv)}
function arena(){const sign=(x,z,r,t,c)=>{const m=new T.Mesh(new T.PlaneGeometry(12,3),new T.MeshBasicMaterial({map:tag(t,c)}));m.position.set(x,4,z);m.rotation.y=r;S.add(m)};
sign(-15,-29.4,0,'แนวรบเงา ARENA','#a0246a');sign(15,29.4,Math.PI,'ชิงชัยคืนนี้','#146a8a');sign(-39.4,-12,1.57,'ทีมฟ้า','#1d5fa8');sign(39.4,12,-1.57,'ทีมแดง','#a82c24');
for(const z of[-12,12])for(const[r,y]of[[1.6,.05],[1.1,.4],[.7,.8]]){const m=new T.Mesh(new T.TorusGeometry(r,.07,6,32),new T.MeshBasicMaterial({color:'#4de8ff'}));m.rotation.x=1.57;m.position.set(0,y,z);S.add(m)}}
function size(){const w=$('g').clientWidth,h=$('g').clientHeight;R.setSize(w,h);cam.aspect=w/h;cam.updateProjectionMatrix()}onresize=size;size();menu();
let last=0,acc=0;(function loop(t=0){acc+=Math.min(100,t-last);last=t;while(acc>16.6){step();acc-=16.6}if(S)R.render(S,cam);requestAnimationFrame(loop)})();
const look=(dx,dy,s)=>{const f=s*(zoom?cam.fov/75:1);yaw-=dx*f;pitch=Math.max(-1.4,Math.min(1.4,pitch-dy*f))};
onkeydown=e=>{if(on&&e.code=='KeyE'){bag();return}k[e.code]=true;if(e.code=='KeyF')ice();if(e.code=='KeyG')toss();if(e.code=='KeyC'&&!e.repeat)crouch=!crouch;if(on&&e.code=='Space')e.preventDefault()};onkeyup=e=>k[e.code]=false;onblur=()=>k={};
const cv=R.domElement;let drag=null,jid=null;cv.oncontextmenu=e=>e.preventDefault();
cv.onpointerdown=e=>{if(e.pointerType=='mouse'){if(e.button==2){zoom=!zoom;return}k.fire=true;if(!document.pointerLockElement&&cv.requestPointerLock){const p=cv.requestPointerLock();p&&p.catch(()=>{})}}else drag={id:e.pointerId,x:e.clientX,y:e.clientY}};
onpointermove=e=>{if(e.pointerType=='mouse'){if(on&&(document.pointerLockElement||e.buttons))look(e.movementX,e.movementY,.0025)}else if(drag&&e.pointerId==drag.id){look(e.clientX-drag.x,e.clientY-drag.y,.006);drag.x=e.clientX;drag.y=e.clientY}else if(e.pointerId===jid)stick(e)};
onpointerup=onpointercancel=e=>{if(e.pointerType=='mouse')k.fire=false;if(drag&&e.pointerId==drag.id)drag=null;if(e.pointerId===jid){jid=null;jx=jy=0;$('j').style.setProperty('--x','0px');$('j').style.setProperty('--y','0px')}};
function stick(e){const r=$('j').getBoundingClientRect();jx=Math.max(-1,Math.min(1,(e.clientX-r.left-55)/45));jy=Math.max(-1,Math.min(1,(e.clientY-r.top-55)/45));$('j').style.setProperty('--x',jx*30+'px');$('j').style.setProperty('--y',jy*30+'px')}
$('j').onpointerdown=e=>{jid=e.pointerId;stick(e)};
for(const[id,n]of[['bg','KeyG'],['bf','fire'],['bf2','fire'],['bj','Space'],['br','KeyR'],['bq','KeyQ']]){const b=$(id);b.onpointerdown=e=>{e.preventDefault();k[n]=true;if(n=='KeyG')toss();if(n=='fire'&&e.pointerType!='mouse')drag={id:e.pointerId,x:e.clientX,y:e.clientY}};b.onpointerup=b.onpointercancel=b.onpointerleave=()=>k[n]=false}
$('bz').onpointerdown=()=>zoom=!zoom;
$('bi').onclick=()=>{if(on)bag()};
$('bw').onpointerdown=ice;
$('bc').onpointerdown=()=>crouch=!crouch;
$('bm').onpointerdown=()=>{if(on&&save.med>0&&me.hp<100&&!me.dead){save.med--;me.hp=Math.min(100,me.hp+50);keep();note('ใช้ยาแล้ว เหลือ '+save.med)}else note(save.med?'ยังใช้ยาไม่ได้':'ไม่มียา รอเก็บจากแอร์ดรอป')};
</script></body></html>

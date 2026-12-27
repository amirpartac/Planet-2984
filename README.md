# Planet-2984
<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Planet 2984</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#080e19;color:white;font-family:Arial}
canvas{display:block}
#hud{position:fixed;top:12px;left:12px;right:12px;pointer-events:none;display:flex;justify-content:space-between;gap:8px}
.panel{background:#101c2cdd;border:1px solid #52718a;border-radius:12px;padding:10px;font-size:13px}
#inventory{line-height:1.8}
#message{position:fixed;top:90px;left:50%;transform:translateX(-50%);background:#10253add;padding:12px 18px;border-radius:12px;display:none;text-align:center;max-width:90%;pointer-events:none}
#controls{position:fixed;bottom:20px;left:15px;right:15px;display:flex;justify-content:space-between;align-items:end;pointer-events:none}
.pad{display:grid;grid-template-columns:48px 48px 48px;grid-template-rows:48px 48px 48px;gap:5px;pointer-events:auto}
.ctrl{border:1px solid #8bb5d0;background:#19364dbb;color:white;border-radius:12px;font-size:20px;touch-action:none}
.up{grid-column:2}.left{grid-column:1;grid-row:2}.down{grid-column:2;grid-row:2}.right{grid-column:3;grid-row:2}
.actions{display:flex;flex-direction:column;gap:10px;pointer-events:auto}
#interact{padding:15px;background:#1b765e;border:1px solid #79d6b4;border-radius:14px;color:white;font-size:15px}
#hint{position:fixed;bottom:5px;left:50%;transform:translateX(-50%);font-size:11px;color:#b9d0df;white-space:nowrap;pointer-events:none}
</style>
</head>
<body>
<div id="hud">
 <div class="panel">🌍 PLANET 2984<br>Survival 0.1</div>
 <div class="panel" id="inventory">
  🪨 سنگ: 0<br>⛓ آهن: 0<br>🔌 قطعات: 0
 </div>
</div>
<div id="message"></div>
<div id="controls">
 <div class="pad">
  <button class="ctrl up" data-key="forward">▲</button>
  <button class="ctrl left" data-key="left">◀</button>
  <button class="ctrl down" data-key="back">▼</button>
  <button class="ctrl right" data-key="right">▶</button>
 </div>
 <div class="actions">
  <button class="ctrl" id="interact">جمع‌آوری / تعامل</button>
  <button class="ctrl" id="look">نگاه آزاد</button>
 </div>
</div>
<div id="hint">برای چرخاندن دوربین، صفحه را لمس و بکش</div>

<script type="module">
import * as THREE from
'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x9b817d);
scene.fog=new THREE.Fog(0x9b817d,35,110);

const camera=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,.1,200);
camera.position.set(0,1.7,8);

const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));
renderer.shadowMap.enabled=true;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xc5dcff,0x59412e,2));
const sun=new THREE.DirectionalLight(0xffd5a0,2.3);
sun.position.set(-15,25,12);
sun.castShadow=true;
scene.add(sun);

const mat=(color,roughness=1)=>new THREE.MeshStandardMaterial({color,roughness});
const ground=new THREE.Mesh(
 new THREE.PlaneGeometry(220,220),
 mat(0x88715e)
);
ground.rotation.x=-Math.PI/2;
ground.receiveShadow=true;
scene.add(ground);

const box=(x,y,z,sx,sy,sz,color)=>{
 const m=new THREE.Mesh(new THREE.BoxGeometry(sx,sy,sz),mat(color));
 m.position.set(x,y,z);m.castShadow=true;m.receiveShadow=true;
 scene.add(m);return m;
};

// سفینه سقوط کرده
const ship=box(5,1.1,-9,3,2.2,7,0x647785);
ship.rotation.z=.17;
box(5,2.3,-9,1.8,.3,2,0x253f53);
const wing=box(2.3,.8,-9,6,.3,1.2,0x495d6a);
wing.rotation.z=-.15;
const fire=new THREE.Mesh(
 new THREE.SphereGeometry(.65,12,12),
 new THREE.MeshBasicMaterial({color:0xff772a})
);
fire.position.set(5,.7,-12.5);
scene.add(fire);

// سنگ‌های محیط
for(let i=0;i<100;i++){
 const x=(Math.random()-.5)*90;
 const z=(Math.random()-.5)*90;
 const r=.3+Math.random()*1.1;
 const rock=new THREE.Mesh(
  new THREE.DodecahedronGeometry(r,0),
  mat(0x655b52)
 );
 rock.position.set(x,r*.55,z);
 rock.rotation.set(Math.random(),Math.random(),Math.random());
 rock.castShadow=true;scene.add(rock);
}

// منابع قابل جمع‌آوری
const resources=[];
const types=[
 {name:'stone',color:0xaaa69d},
 {name:'iron',color:0xb47b55},
 {name:'parts',color:0x47c6d9}
];
for(let i=0;i<24;i++){
 const type=types[i%3];
 const obj=new THREE.Mesh(
  new THREE.OctahedronGeometry(.65,0),
  new THREE.MeshStandardMaterial({color:type.color,emissive:type.color,emissiveIntensity:.12})
 );
 obj.position.set((Math.random()-.5)*38,.8,-5-Math.random()*35);
 obj.userData={type:type.name};
 scene.add(obj);resources.push(obj);
}

// afternoon bot
const bot=new THREE.Group();
const body=new THREE.Mesh(new THREE.BoxGeometry(.65,.8,.5),mat(0xe1e7e9));
body.position.y=1.05;bot.add(body);
const head=new THREE.Mesh(new THREE.BoxGeometry(.55,.4,.5),mat(0x9bbbc9));
head.position.y=1.65;bot.add(head);
const eye=new THREE.Mesh(new THREE.BoxGeometry(.3,.09,.04),
 new THREE.MeshBasicMaterial({color:0x35eaff}));
eye.position.set(0,1.67,.26);bot.add(eye);
for(const x of [-.2,.2]){
 const leg=new THREE.Mesh(new THREE.BoxGeometry(.16,.55,.17),mat(0x536a79));
 leg.position.set(x,.35,0);bot.add(leg);
}
bot.position.set(1,0,5);
scene.add(bot);

// کنترل‌ها
const keys={};
document.querySelectorAll('[data-key]').forEach(b=>{
 const k=b.dataset.key;
 b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true});
 ['pointerup','pointerleave','pointercancel'].forEach(ev=>
 b.addEventListener(ev,()=>keys[k]=false));
});
addEventListener('keydown',e=>{
 keys[e.key.toLowerCase()] = true;
});
addEventListener('keyup',e=>{
 keys[e.key.toLowerCase()] = false;
});

let yaw=0,pitch=0,drag=null;
renderer.domElement.addEventListener('pointerdown',e=>{
 drag={x:e.clientX,y:e.clientY};
});
renderer.domElement.addEventListener('pointermove',e=>{
 if(!drag)return;
 const dx=e.clientX-drag.x,dy=e.clientY-drag.y;
 yaw-=dx*.005;
 pitch=Math.max(-1,Math.min(1,pitch-dy*.004));
 drag={x:e.clientX,y:e.clientY};
});
renderer.domElement.addEventListener('pointerup',()=>drag=null);
renderer.domElement.addEventListener('pointercancel',()=>drag=null);

let count={stone:0,iron:0,parts:0};
const inventory=document.getElementById('inventory');
const message=document.getElementById('message');
let messageTimer;
function say(t){
 message.textContent=t;message.style.display='block';
 clearTimeout(messageTimer);
 messageTimer=setTimeout(()=>message.style.display='none',2300);
}
function updateInventory(){
 inventory.innerHTML=`🪨 سنگ: ${count.stone}<br>⛓ آهن: ${count.iron}<br>🔌 قطعات: ${count.parts}`;
}

document.getElementById('interact').onclick=()=>{
 let nearest=null,dist=3;
 for(const obj of resources){
  if(!obj.visible)continue;
  const d=obj.position.distanceTo(camera.position);
  if(d<dist){dist=d;nearest=obj;}
 }
 if(nearest){
  count[nearest.userData.type]++;
  nearest.visible=false;
  updateInventory();
  say('منبع جمع‌آوری شد! afternoon bot: ثبت اطلاعات.');
 }else{
  const d=camera.position.distanceTo(ship.position);
  if(d<5)say('سفینه آسیب دیده است. قطعات الکترونیکی لازم داریم.');
  else say('منبعی در نزدیکی تو نیست.');
 }
};

// حرکت و همراهی ربات
const clock=new THREE.Clock();
function animate(){
 requestAnimationFrame(animate);
 const dt=Math.min(clock.getDelta(),.05);
 let forward=keys.forward||keys.w||keys.arrowup;
 let back=keys.back||keys.s||keys.arrowdown;
 let left=keys.left||keys.a||keys.arrowleft;
 let right=keys.right||keys.d||keys.arrowright;
 let speed=7*dt;
 const dir=new THREE.Vector3(-Math.sin(yaw),0,-Math.cos(yaw));
 const side=new THREE.Vector3(Math.cos(yaw),0,-Math.sin(yaw));
 if(forward)camera.position.addScaledVector(dir,speed);
 if(back)camera.position.addScaledVector(dir,-speed);
 if(left)camera.position.addScaledVector(side,-speed);
 if(right)camera.position.addScaledVector(side,speed);
 camera.position.x=Math.max(-100,Math.min(100,camera.position.x));
 camera.position.z=Math.max(-100,Math.min(100,camera.position.z));
 camera.rotation.order='YXZ';
 camera.rotation.set(pitch,yaw,0);
 const target=camera.position.clone().add(new THREE.Vector3(Math.sin(yaw),0,Math.cos(yaw)).multiplyScalar(2));
 target.y=0;
 bot.position.lerp(target,Math.min(dt*2,1));
 bot.position.y=Math.abs(Math.sin(performance.now()*.004))*.06;
 bot.lookAt(camera.position.x,bot.position.y,camera.position.z);
 resources.forEach(o=>{if(o.visible)o.rotation.y+=dt*.7});
 fire.scale.y=.8+Math.sin(performance.now()*.008)*.2;
 renderer.render(scene,camera);
}
animate();

addEventListener('resize',()=>{
 camera.aspect=innerWidth/innerHeight;
 camera.updateProjectionMatrix();
 renderer.setSize(innerWidth,innerHeight);
});
say('به سیاره ۲۹۸۴ خوش آمدی. منابع را پیدا کن!');
</script>
</body>
</html>

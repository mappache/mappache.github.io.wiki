# Bienvenido a la wiki Mappache!

**_Aqui se realizan los comentarios importantes para tener en cuenta durante un tiempo_**


En Awe-standard.js existe la funcion awe_mesh_object.move_to (position, animation) (linea 486) que es una buena pista para animar .obj o .js 

linea 578: autoplay_texture, utilizar una textura como un video.

Usar three.min.js o three.js porque Three.js asume que las carpetas que requiere estan en el mismo lugar que el archivo, sin embargo, three.js crea carpetas ocultas.

## * **Three.js**


Si surgen más consultas o faltan cosas: https://threejs.org/examples/

### OrbitControls

* `controls = new THREE.OrbitControls( camera, renderer.domElement )`

### Animation

1.  `skinnedMesh.nombrearchivo.useVertexTexture = false;
  					 var animation = new THREE.Animation(
      				         skinnedMesh,
    				         geometry.animation
     					 ); `
### Start the animation:

2. `animation.play();
					scene.add( skinnedMesh );
					mixer = new THREE.AnimationMixer( skinnedMesh );
					mixer.clipAction( skinnedMesh.geometry.animations[ 0 ] ).play();
				}); `

3. `function animate() {
				requestAnimationFrame( animate );
				if( mixer ) mixer.update( clock.getDelta() );
				controls.update();
				render();
				stats.update();
			}`
5. `function render() {
				renderer.render( scene, camera );
			}`

## * **Awe.js**

Si surgen más consultas o faltan cosas: https://github.com/awe-media/awe.js/wiki/awe.js-api-overview



## updated 12/19/2026 ✂ 📋 🌀 :ramen: v1.8.9

#### quality ue4/5 config and for reference/customization/optimization/learning

#### open/create Engine.ini and copy pasta %localappdata% (make read only*)

#### check/change "for performance" options (left to right, performance to quality)

#### after pasta open game and change graphics to your spec(in game switches can override ini*) then restart game*

#### recommended* to delete %localappdata%\nvidia\dxcache and %localappdata%\d3dscache

#### you may need/want to uncomment ray tracing main/test 1 for various reasons*

---

```ini
;info vram and ram customize (add under base config)
;r.streaming.dropmips=0; 1 to lower vram usage def 0 test
;r.virtualtexturereducedmemory=1; 1 to lower vram usage def 0 test
r.lumenscene.surfacecache.atlassize=4096; 2048 to lower vram usage def 4096 test
r.nanite.streaming.streamingpoolsize=1024; 512,768,1024 to lower vram usage def 512 test
r.rendertargetpoolmin=400; 200,300,350,400,1000 to lower vram usage def 200
r.streaming.hiddenprimitivescale=0.5; 0,0.25 to lower vram usage def 0.5
r.streaming.maxtempmemoryallowed=50; 50,75,100 to lower ram usage def 50
r.streaming.poolsize=4000; 400,600,800,1000,2000,3000 to lower vram usage def 1000
r.vt.poolsizescale=1; 0.4,0.6,0.8,1,1.5,2 to lower vram usage def 1

;info scaling main test (add under base config)
;r.mipmaplodbias=0; automatic def 0
;r.ngx.dlss.quality=-1; -2,-1,0,1,2 ultra performance,performance,balanced,quality,ultra quality def -1
;r.screenpercentage=50; 33,50,59,67,77,100 automatic def 100
;sg.resolutionquality=50; 33,50,59,67,77,100 automatic def 100
perfindexvalues_resolutionquality=50 71 87 100 100; hidden ue scaling def 50 71 87 100 100

;info can cause crash or break things in some games test (add under base config)
;fx.niagara.asyncgputrace.hwraytraceenabled=0; def 1 test
;r.allowstaticlighting=0; def 1
;r.discardunusedquality=1; def 0 test
;r.generatelandscapegidata=0; def 1 test
;r.heterogeneousvolumes=1; def 1 test
;r.hzbocclusion=0; def 0
;r.meshstreaming=1; 1 is experimental def 0 test
;r.nanite.streaming.reservedresources=1; 1 is experimental def 0 test
;r.supportdepthonlyindexbuffers=0; def 1 test
;r.supportreversedindexbuffers=0; def 1 test
r.lumen.samplefog=0; def 0 test
r.ngx.dlss.denoisermode=0; ray reconstruction def 0 test
r.scenecolorformat=3; 2,3,4 for performance def 4
r.useclustereddeferredshading=0; to be removed def 0 test

;info sharpness test (add under base config)
r.ngx.dlss.sharpness=0.5; def 0 test
r.tonemapper.sharpen=0; 0,0.5,1,2 def -1 test

;info lightfunctionatlas test (add under base config)
r.deferred.useslightfunctionatlas=1; def 0 test
r.lightfunctionatlas.format=1; 0 for performance def 0 test
r.lightfunctionatlas.maxlightcount=-1; experimental def -1
r.lightfunctionatlas.size=4; 2 experimental def 4 test
r.lightfunctionatlas.slotresolution=128; 512 experimental def 128 test
r.lightfunctionatlas=1; experimental def 1 test
r.translucent.useslightfunctionatlas=0; def 0 test
r.volumetricfog.useslightfunctionatlas=1; def 1 test

;info ao main (add under base config)
;r.ambientocclusion.method=0; 0,1 ssao or gtao def 0
;r.aoapplytostaticindirect=0; def 0 test
;r.aoheightfieldocclusion=1; def 1 test
;r.aoquality=1; 0,1,2 for performance def 2 test
;r.defaultfeature.ambientocclusion=1; def 1
;r.defaultfeature.ambientocclusionstaticfraction=0; def 1 test
;r.distancefieldao=0; def 1 test
;r.generatemeshdistancefields=1; def 1
;r.lumen.diffuseindirect.ssao=1; def 0 test
;r.lumen.screenprobegather.shortrangeao=0; def 1 test
r.ambientocclusionlevels=-1; 0,1,2,3 for performance def -1
r.ambientocclusionstaticfraction=-1; 0,1 for performance def -1
r.lumen.screenprobegather.screenspacebentnormal=1; def 1 test
r.lumen.screenprobegather.shortrangeao.bentnormal=1; def 1 test

;info ao (add under base config)
;r.ambientocclusion.compute.smooth=1; def 1
;r.ambientocclusion.compute=0; 0,1,2,3 def 0 test
;r.ambientocclusionmaxquality=60; 0,60,-60,100 def 100 test
;r.ambientocclusionmiplevelfactor=0.5; 1,0.6,0.4 def 0.5 test
;r.ambientocclusionradiusscale=1; 0.85,1,1.5 def 1 test
;r.aoglobaldistancefieldcachemostlystaticseparately=1; def 1
;r.aoglobaldistancefieldrepresentheightfields=1; def 1
;r.aoviewfadedistancescale=0.7; def 0.7
;r.gtao.numangles=2; 2,4 def 2
r.lumen.screenprobegather.shortrangeao.screenspace.foliageocclusionstrength=0.7; 0.2,0.3,0.4,0.5 def 0.7 test
r.lumen.screenprobegather.shortrangeao.screenspace.slopecomparetolerancescale=0.5; 1 def 0.5 test

;info vsm main test (add under base config)
r.shadow.nanite=1; def 1 test
r.shadow.nanitelodbias=0; 2,1,0 for performance def 1 test
r.shadow.virtual.enable=1; 0 for performance def 1
r.shadow.virtual.forceonlyvirtualshadowmaps=1; def 1
r.shadow.virtual.nonnanitevsm=1; def 1 test
r.water.singlelayer.depthprepass=1; def 1
r.water.singlelayer.shaderssupportvsmfiltering=0; def 0 test
r.water.singlelayer.vsmfiltering=0; def 0 test

;info shadow main test (add under base config)
;r.shadow.distancescale=1; 0.8,0.85,0.9,1,2 for performance def 1 test
r.contactshadows.overrideshadowcastingintensity=-1; 50 def -1 test
r.dfdistancescale=1; def 1 test
r.dfshadowquality=3; 0,1,2,3 for performance def 3 test
r.shadow.csm.maxcascades=4; 2,4,10 for performance def 10
r.shadow.csm.transitionscale=1; 0.8,1,2 def 1 test
r.shadow.maxcsmresolution=1024; 1024,2048,4096 for performance def 2048
r.shadow.maxresolution=1024; 1024,2048,4096 for performance def 2048
r.shadow.preshadowresolutionfactor=0.5; 0.5,1 for performance def 1
r.shadow.radiusthreshold=0.02; 0.06,0.05,0.04,0.03,0.02,0.01 for performance def 0.01 test
r.shadowquality=5; 3,4,5 for performance def 5 test

;info ray tracing lumen nanite tracemeshsdfs HWRT SWRT test (add under base config)
r.lumen.diffuseindirect.allow=1; def 1
r.lumen.reflections.allow=1; def 1 test
;
r.nanite.raytracing=0; def 1 test
;
r.lumen.tracemeshsdfs.allow=0; 0 for performance def 1 test
;
;r.lumen.tracemeshsdfs.tracedistance=180; def 180 test
r.lumen.reflections.tracemeshsdfs=1; 0 for performance def 1 test
r.lumen.screenprobegather.tracemeshsdfs=1; 0 for performance def 1 test
r.lumen.tracemeshsdfs=1; 0 for performance def 0 test
r.lumenscene.directlighting.offscreenshadowing.tracemeshsdfs=0; 0 for performance def 1 test
;
r.lumen.hardwareraytracing=1; 1 for performance def 0
;
r.lumen.radiancecache.hardwareraytracing=1; def 1
r.lumen.reflections.hardwareraytracing=0; 0 for performance def 1 test
r.lumen.screenprobegather.hardwareraytracing=1; def 1
r.lumen.translucencyvolume.hardwareraytracing=0; 0 for performance def 1 test
r.lumenscene.directlighting.hardwareraytracing=1; def 1 test
r.lumenscene.radiosity.hardwareraytracing=1; def 1 test
;
r.lumen.screenprobegather=1; def 1 test
r.lumenscene.directlighting=1; def 1 test
r.lumenscene.farfield=0; 0 for performance def 0 test
r.lumenscene.radiosity=1; 0 for performance def 1 test
;
r.lumen.radiancecache.hardwareraytracing.retrace.farfield=0; def 1
r.lumen.reflections.hardwareraytracing.retrace.farfield=0; def 1
r.lumen.screenprobegather.hardwareraytracing.retrace.farfield=0; def 1
r.lumenscene.directlighting.hardwareraytracing.farfield=0; def 1
r.lumenscene.farfield.maxtracedistance=100000; 100000,300000,500000,1000000 is 1km,3km,5km,10km def 1000000 test
;
r.raytracing.scene.buildmode=1; def 1

;info ray tracing main test (add under base config)
;r.raytracing.enable=0; 0 disables lumen hardwareraytracing and can hide custom effect piplines def 1 test
;r.raytracing=0; 0 disables lumen hardwareraytracing and can hide custom effect piplines def 0 test

;info ray tracing test 1 (add under base config)
;r.raytracing.enableingame=0; def 1
;r.raytracing.enableondemand=0; def 0
;r.raytracing.forceallraytracingeffects=0; def -1

;info ray tracing test 2 (add under base config)
r.raytracing.geometry.landscape=0; 1 for RT games usually def 1 test
r.raytracing.geometry.skeletalmeshes.lodbias=2; 2 for performance def 0 test
r.raytracing.geometry.skeletalmeshes=0; 1 for RT games usually def 1 test
r.raytracing.geometry.staticmeshes=0; 1 for RT games usually def 1 test
r.meshcardrepresentation.skeletalmesh=0; def 1 test

;info ray tracing test 3 (add under base config)
;r.raytracing.shadows.lodtransitionend=5000; def 5000
;r.raytracing.shadows.lodtransitionstart=4000; def 4000
;r.raytracing.shadows.maxbatchsize=8; def 8
r.distancefields.supportevenifhardwareraytracingsupported=1; def 1 test
r.hairstrands.raytracing=0; 0 for performance def 1
r.heterogeneousvolumes.hardwareraytracing=0; def 0
r.lumen.hardwareraytracing.lightingmode=0; 0,1,2,3 hit lighting def 0 test
r.lumen.reflections.hardwareraytracing.translucent.refraction.enableforproject=0; 0 for performance def 1 test
r.lumen.screenprobegather.shortrangeao.hardwareraytracing=0; def 0
r.manylights.hardwareraytracing=0; def 1
r.raytracing.culling.angle=1; 1,0.75,0.5 def 1 test
r.raytracing.culling.maxobjectradius=15000; 10000,15000,25000 def 10000 test
r.raytracing.culling.radius=15000; 10000,15000,30000 100m,150m,300m def 30000 test
r.raytracing.culling.startradius=1500; 1000,1500,4000 def 1000 test
r.raytracing.culling.usedistancetobox=1; 0,1 def 1 test
r.raytracing.culling=3; 3,2,1 for performance def 3 test
r.raytracing.dynamicgeometry.maxupdateprimitivesperframe=20000; 10000,20000,30000 def -1 test
r.raytracing.dynamicgeometry.prioritybasedupdate=1; def 0 test
r.raytracing.dynamicgeometrylastrendertimeupdatedistance=3000; def 5000 test
r.raytracing.enablematerials=1; def 1
r.raytracing.excludedecals=1; def 0 test
r.raytracing.excludetranslucent=1; def 0 test
r.raytracing.geometry.cable=0; def 1 test
r.raytracing.geometry.geometrycache=0; def 1 test
r.raytracing.geometry.geometrycollection.wpo=0; 0 for performance def 1 test
r.raytracing.geometry.geometrycollection=0; def 0 test
r.raytracing.geometry.instancedstaticmeshes=1; def 1
r.raytracing.geometry.landscape.fractionallodupdatethreshold=0.3; 0.3 def 0 test
r.raytracing.geometry.landscape.lodsupdateeveryframe=-1; def 0 test
r.raytracing.geometry.nanite.minmeshsize=100; 200,150,100 def 100 test
r.raytracing.geometry.naniteproxies.wpo=0; 0 for performance def 1 test
r.raytracing.geometry.naniteproxies=1; def 1
r.raytracing.geometry.niagarameshes=0; def 1 test
r.raytracing.geometry.niagararibbons=0; def 1 test
r.raytracing.geometry.niagarasprites=0; def 1 test
r.raytracing.geometry.proceduralmeshes=0; def 1 test
r.raytracing.geometry.splinemeshes=0; def 1 test
r.raytracing.geometry.staticmeshes.wpo.culling=1; def 1
r.raytracing.geometry.staticmeshes.wpo.cullingradius=5000; def 12000
r.raytracing.geometry.staticmeshes.wpo=0; def 1
r.raytracing.geometry.text=0; def 1 test
r.raytracing.instancedstaticmeshes=1; def 1
r.raytracing.lightfunction=1; def 1
r.raytracing.nanite.mode=0; 0,1 for performance def 0 test
r.raytracing.normalbias=0.1; def 0.1
r.raytracing.shadows.acceptfirsthit=1; def 0 test
r.raytracing.shadows.enablematerials=0; def 1 test
r.raytracing.shadows.enabletwosidedgeometry=0; 0 for performance def 1 test
r.raytracing.shadows.lights.directional=0; def 1 test
r.raytracing.shadows.lights.point=0; def 1 test
r.raytracing.shadows.lights.rect=0; def 1 test
r.raytracing.shadows.lights.spot=0; def 1 test
r.raytracing.streaming.boostrequestpriorityforalwaysresidentgeometries=1; def 0 test
r.raytracing.streaming.processalwaysresidentrequestswhenframesarenotrendered=1; def 0 test
r.raytracing.usetexturelod=1; 0,1 def 0 test
r.staticmesh.raytracingproxies=1; def 1 test

;info ray tracing test 4 (add under base config)
r.pathtracing=0; def 1 test
r.raytracing.ambientocclusion=0; def -1
r.raytracing.excludesky=1; def 1
r.raytracing.geometry.landscapegrass=0; def 0
r.raytracing.globalillumination=0; def -1
r.raytracing.reflections=0; def -1
r.raytracing.shadows.translucency=0; def 0
r.raytracing.shadows=0; def 0
r.raytracing.skylight=0; def 0
r.raytracing.stochasticrectlight=0; def 0
r.raytracing.translucency=0; def -1
r.volumetricfog.injectraytracedlights=0; def 0

;info mega lights main test (add under base config)
;r.forward.lightbuffer.mode=1; no def test
;r.megalights.allowed=1; def 1
;r.megalights.enableforproject=1; def 0 test
;r.megalights.hardwareraytracing.farfield=1; def 0 test
r.megalights.defaultshadowmethod=0; 0,1 for RT,VSM def 0
r.megalights.frontlayertranslucency.allow=0; 0 for performance def 0 test
r.megalights.hardwareraytracing=1; 1 for performance def 1
r.megalights.softwareraytracing.allow=0; def 0 test
r.megalights.softwareraytracing=0; def 0 test

;info mega lights test (add under base config)
;r.megalights.directionallights=0; 1 def 0 test
;r.megalights.firstperson.lightingscale=0; 0 def 1 test
;r.megalights.hardwareraytracing.endbias=30; 30 def 1 test
;r.megalights.hardwareraytracing.farfield.bias=400; 200,400 def 200 test
;r.megalights.lightpowerdelta.lightfunctions=0; 1 def 0 test
;r.megalights.temporal.historydistancethreshold=0.02; 0.02 def 0.03 test
;r.megalights.translucencyvolume.downsamplefactor=2; 2,1 for performance def 2
;r.megalights.translucencyvolume.farcascadelocallightingmultiplier=2; 2,1 def 1 test
;r.megalights.volume.unified=1; 0 def 1 test
r.megalights.directionallightsamplefraction=0.5; def 0.5 test
r.megalights.downsamplemode=2; 2,1 for performance def 2 test
r.megalights.frontlayertranslucency.softshadows=0; def 1 test
r.megalights.frontlayertranslucency.specularonly=1; def 0 test
r.megalights.frontlayertranslucency.texturedrectlights=0; def 1 test
r.megalights.hardwareraytracing.bias=1; def 1 test
r.megalights.lightattenuationfalloff=0.18; def 0.18 test
r.megalights.numsamplesperpixel=4; 2 for performance def 4 test
r.megalights.screentraces.firstperson=1; def 1
r.megalights.screentraces.hair=1; def 1
r.megalights.screentraces.maxdistance=100; def 100
r.megalights.screentraces.quality=1; def 1
r.megalights.screentraces=1; def 1
r.megalights.temporal=1; def 1
r.megalights.translucencyvolume.spatial=0; 0 for performance def 1 test
r.megalights.transmission=1; def 1
r.megalights.volume.minsampleweight=0.1; def 0.1
r.megalights.volume.numsamplespervoxel=2; def 2
r.visibility.locallightprimitiveinteraction=2; def 2 test

;info switches test (add under base config)
;fx.niagara.collision.cpuenabled=0; def 1 test
;fx.niagara.qualitylevel=2; 0,1,2,3 for performance def 3
;fx.qualitylevelspawnratescalereferencelevel=2; def 2
;r.allowhdr=0; def 0
;r.allowlandscapeshadows=1; 0 for performance def 1
;r.anisotropicmaterials=1; 0,1 for performance def 0
;r.detailmode=2; 0,1,2,3 for performance def 3
;r.distancefieldshadowing=1; def 1
;r.hairstrands.enable=1; def 1 test
;r.hdr.enablehdroutput=0; def 0
;r.lensflarequality=2; 0,1,2 def 2
;r.lumen.screenprobegather.screentraces=1; 0 for performance def 1 test
;r.manylights=0; 0,1,2 is experimental def 0 test
;r.materialqualitylevel=1; 0,2,1,3 for performance def 1
;r.particlelightquality=1; 0,1,2 for performance def 2
;r.shadow.cachedshadowscastfrommovableprimitives=1; 0 for performance def 1 test
;r.water.enableshallowwatersimulation=1; def 1 test
;r.water.enableunderwaterpostprocess=1; def 1 test
;r.water.singlelayer.distancefieldshadow=1; def 1 test
;r.water.singlelayer.shaderssupportdistancefieldshadow=1; def 1 test
;r.water.singlelayer.ssr=1; 0,1 for performance def 1
r.dynamicglobalilluminationmethod=1; 0,1,2 none,lumen,ssgi def 0
r.hairstrands.skylighting=1; def 1
r.hairstrands.usecardsinsteadofstrands=1; 1 for performance def 0 test
r.lightfunctionquality=1; 1,2,3 for performance def 2 test
r.lumen.reflections.samplescenecolorathit=1; 0,1,2 def 1 test
r.lumen.reflections.screentraces=1; def 1 test
r.lumen.translucencyreflections.frontlayer.allow=0; 0 for performance def 1
r.lumen.translucencyreflections.frontlayer.enable=0; 0 for performance def 0
r.lumen.translucencyreflections.frontlayer.enableforproject=0; 0 for performance def 0
r.lumen.translucencyreflections.radiancecache=1; def 1
r.lumen.translucencyvolume.enable=1; def 1
r.lumen.translucencyvolume.tracefromvolume=1; 0 for performance def 1 test
r.reflectionmethod=1; 0,1,2 none,lumen,ssr def 0
r.refractionquality=1; 0,1,2,3 for performance def 2 test
r.ssgi.enable=0; def 0
r.ssgi.quality=0; 0,1,2,3,4 for performance def 3
r.ssr.quality=2; 0,1,2,3,4 for performance def 3
r.subsurfacescattering=1; 0 for performance def 1
r.texturestreaming=1; def 1
r.water.singlelayer.reflection=1; 0,1,2,3 def 1 test

;info test (add under base config)
;d3d12.adjusttexturepoolsizebasedonbudget=0; 1 is experimental def 0 test
;d3d12.syncwithdwm=0; def 0
;fx.allowgpusorting=1; def 1
;fx.batchasyncbatchsize=32; 16,32,64 def 32 test
;fx.niagara.forcelasttickgroup=0; def 0 test
;fx.niagaraallowgpuparticles=1; def 1
;p.animdynamics=1; def 1
;p.animdynamicslodthreshold=-1; def -1
;p.animdynamicsrestrictlod=-1; def -1
;p.animdynamicswind=1; def 1
;p.clothphysics.usetaskthread=1; def 1
;p.clothphysics=1; def 1
;p.ragdollphysics=1; def 1
;p.rigidbodylodthreshold=-1; def -1
;p.rigidbodynode=1; def 1
;r.allowpointlightcubemapshadows=1; def 1
;r.aoglobaldistancefield.mipfactor=4; 8,4 for performance def 4
;r.aoglobaldistancefield=1; def 1
;r.aoglobaldistancefieldclipmapupdatesperframe=2; 1,2 def 2 test
;r.aomaxviewdistance=10000; 10000,20000 is 100m,200m def 20000 test
;r.aospecularocclusionmode=1; def 1 test
;r.capsuledirectshadows=1; def 1
;r.capsuleindirectshadows=1; def 1
;r.customdepth.order=2; 1 after basepass def 2 test
;r.d3d11.depth24bit=0; 1 for performance def 0 test
;r.d3d12.depth24bit=0; 1 for performance def 0 test
;r.decal.fadedurationscale=1; def 1 test
;r.decal.fadescreensizemult=1; def 1
;r.decal.stencilsizethreshold=0.1; def 0.1
;r.defaultfeature.autoexposure.bias=0; def 1 test
;r.defaultfeature.autoexposure.extenddefaultluminancerange=1; def 1s
;r.defaultfeature.autoexposure.method=1; def 0 test
;r.defaultfeature.autoexposure=0; def 1 test
;r.distancefields.brickatlasmaxsizez=16; def 32 test
;r.distancefields.maxpermeshresolution=128; def 256 test
;r.earlyzpassonlymaterialmasking=1; def 0 test
;r.eyeadaptation.blackhistogrambucketinfluence=0.01; 0.01 def 0 test
;r.eyeadaptation.cachedlightingpreexposure=4; def 4 test
;r.eyeadaptation.exponentialtransitiondistance=1.5; 10 def 1.5 test
;r.gbufferdiffusesampleocclusion=0; def 0
;r.gpudefrag.maxrelocations=2; 2 def 10 test
;r.gpuscene.maxpooleduploadbuffersize=512000; 512000 def 256000 test
;r.gpuskin.support16bitboneindex=1; def 0 test
;r.heterogeneousvolumes.allowed=1; def 1
;r.heterogeneousvolumes.applyfoginscattering=1; def 1
;r.heterogeneousvolumes.downsamplefactor=2; 8,4,2,1 def 1 test
;r.heterogeneousvolumes.maxstepcount=96; 96,128,256,512,1024 def 512 test
;r.heterogeneousvolumes.shadows.maxsamplecount=8; 8,16 def 8 test
;r.heterogeneousvolumes.shadows.resolution=256; 128,256,512,1024 def 512 test
;r.heterogeneousvolumes.shadows=0; def 0
;r.heterogeneousvolumes.useexistencemask=0; 0,1 def 1 test
;r.hlod.forcedisablecastdynamicshadow=0; def 0
;r.landscapelodbias=0; 1 for performance def 0 test
;r.lumen.allowhwrtforallviewsifanyviewhaslumengi=1; def 1
;r.lumen.screenprobegather.injectlightstoprobes=0; 1 is experimental def 0
;r.parallelshadows=1; def 1
;r.parallelshadowsnonwholescene=0; def 0
;r.postprocessing.disablematerials=0; def 0
;r.postprocessing.downsamplechainquality=1; 0,1 def 1 test
;r.postprocessing.downsamplequality=0; 0,1 def 0 test
;r.postprocessing.prefercompute=0; gpu dependent def 0 test
;r.postprocessing.quarterresolutiondownsample=0; 1,0 def 0
;r.postprocessingcolorformat=0; def 0
;r.sceneculling.explicitcellbounds=1; def 1
;r.shadow.cachepreshadow=1; def 1
;r.shadow.cachewholesceneshadows=1; def 1
;r.shadow.csmcaching=1; def ? test
;r.shadow.forcesinglesampleshadowingfromstationary=0; def 0
;r.shadow.loddistancefactor=8; 1,4,8 def 1 test
;r.shadow.perobject=1; def 1
;r.shadow.preshadows=1; def 1
;r.shadow.virtual.onepassprojection.maxlightsperpixel=32; 4,8,16,32 def 16 test
;r.ssr.compute=1; def 0 test
;r.ssr.tiledcomposite=0; def 0
;r.sss.subsurfacecolorastansmittanceatdistance=0.1; 0.1 def 0.15 test
;r.staticmesh.defaultmeshpainttexturesupport=1; def 1 test
;r.staticmesh.minlodqualitylevel=-1; def -1 test
;r.streaming.framesforfullupdate=15; 15 def 5 test
;r.streaming.maxhiddenprimitiveviewboost=1.5; def 1.5
;r.supportallshaderpermutations=0; def 0
;r.supportmateriallayers=1; 0,1 for performance def 1
;r.supportpointlightwholesceneshadows=1; def 1
;r.supportstexture2darraystreaming=1; def 1
;r.supportsvolumetexturestreaming=1; def 1
;r.volumetricrendertarget.reprojectionboxconstraint=0; def 0 test
;r.vulkan.depth24bit=0; def 0
niagara.createshadersonload=0; def 0
niagara.ribbon.gpuallocatemaxcount=1; def 1
niagara.ribbon.gpubufferalign=512; def 512
p.chaos.accelerationstructurecacheoverlappingleaves=0; 0 def 1 test
p.updaterigidbodyscaling=0; def 1 test
r.createshadersonload=0; def 0
r.customdepth=3; def 1 test
r.customdepthtemporalaajitter=1; def 1
r.hairstrands.composeaftertranslucency=0; def 1 test
r.hairstrands.dofdepth=0; def 1 test
r.hairstrands.shadow.castshadowwhennonvisible=0; def 1 test
r.hairstrands.voxelization.virtual.jitter=2; def 1 test
r.lowresolutiontranslucency.enable=1; def 1 test
r.lumen.irradiancefieldgather=0; 1 is experimental def 0
r.lumen.reflections.hairstrands.screentrace=0; def 1 test
r.lumen.reflections.hairstrands.voxeltrace=0; def 1 test
r.lumen.restirgather=0; def 0
r.lumen.samplefog.reflectionsonly=1; def 1
r.lumen.samplefog.startingoffsetratio=0.3; 0.3 def 0.2 test
r.nanite.vsminvalidateonloddelta=0; 1 is experimental def 0
r.rectlightatlas.maxresolution=4096; 2048 to lower vram usage def 4096 test
r.reflections.denoiser.temporalaccumulation=0; def 1 test
r.reflections.denoiser=2; def 2
r.shadow.virtual.clipmap.firstcoarselevel=15; 12,16,18 def 15 test
r.shadow.virtual.clipmap.greedylevelselection=0; def 0 test
r.shadow.virtual.clipmap.lastlevel=22; 16,18 def 22 test
r.shadow.virtual.clipmap.mincameraviewportwidth=0; def 0
r.shadow.virtual.clipmap.wpodisabledistance.invalidateonscalechange=1; def 0 test
r.shadow.virtual.clipmap.wpodisabledistance.lodbias=-1; -3,-2,-1,2,3,4 def 3 test
r.shadow.virtual.distantlightforcecachefootprintfraction=1; 1 for performance def 0 test
r.shadow.virtual.markcoarsepagesdirectional=2; 0,2,1 def 1
r.shadow.virtual.markpixelpagesmipmodelocal=0; 2,0,1 def 0 test
r.shadow.virtual.nonnanite.includeincoarsepages=0; 0 def 1 test
r.shadow.virtual.pagemarkingpixelstridex=4; 6,4,2 def 2 test
r.shadow.virtual.pagemarkingpixelstridey=4; 6,4,2 def 2 test
r.shadow.virtual.smrt.extrapolatemaxslopelocal=0.05; def 0.05 test
r.shadow.virtual.smrt.raylengthscaledirectional=1.5; def 1.5 test
r.skyatmosphere.samplelightshadowmap=0; 0 for performance skyatmosphere shadowing def 1 test
r.ssr.experimentaldenoiser=0; def 0
r.ssr.maxroughness=0.95; 0.6,0.7,0.8,0.95,1 def -1 test
r.sss.burley.bilateralfilterkernelfunctiontype=0; 0,1 for performance def 1 test
r.sss.burley.quality=0; 0,1 for performance def 1 test
r.streaming.allowparallelrenderassetstreamingmanagerincrementalupdate=1; def 1 test
r.streaming.allowpartiallyresidentmipstreamout=1; def 1 test
r.streaming.enabletexturessamplingstreamingcache=1; def 1 test
r.streaming.maxtextureuvdensity=4; 4,8 def 0 test
r.streaming.minlevelrenderassetscreensize=100; def 100
r.streaming.workercountforparallelrenderassetstreamingmanagerincrementalupdate=-1; default -1 test
r.supportatmosphericfog=0; def 1 test
r.supportlowqualitylightmaps=0; def 1 test
r.tsr.16bitvalu.nvidia=0; def 0
r.tsr.16bitvalu=0; def 1
r.volumetriccloud.shadow.sampleatmosphericlightshadowmap=0; 0 for performance cloud shadowing def 1 test
r.vt.maxcontinuousupdatesperframe=1; def 1
r.vt.maxreleasedperframe=5; def 5 test
r.vt.maxtilesproducedperframe=30; def 30
r.vt.maxuploadsperframe.streaming=32; def 32 test
r.vt.maxuploadsperframe=2; def 2 test
r.vt.numgathertasks=1; 1,2,4,6,8,10 cpu dependent def 1 test
r.vt.pagefreethreshold=15; def 15 test
r.vt.tilebordersize=2; 2 def 4 test
r.vt.transcoderetireage=60; def 60
r.water.singlelayerwater.supportcloudshadow=0; def 0 test
```

---

#### base config (add first)

```ini
[core.log]
global=off;

[crashreportclient]
bagreetocrashupload=0;
ballowtobecontacted=0;
bimplicitsend=0;
bisallowedtoclosewithoutsending=1;
bisallowedtosendwithoutdetailedinfo=0;
bsendlogfile=0;
bsendunattendedbugreports=0;
cansendwhenuifailedtoinitialize=0;
crashreportreceiverip=;
datarouterurl=;
ensure.recorddump=0;
stall.recorddump=0;
uiinitretrycount=0;

[gametelemetry]
authenticationkey=;
configkey=;
configurl=;
ingesturl=;
logwarnings=;
maxbuffersize=;
maxcountpermessage=;
maxuniquemessages=;
querytakelimit=;
queryurl=;
sendinterval=;

[/script/engine.engine]
bpauseonlossoffocus=0;
bsmoothframerate=0;
busefixedframerate=0;

[windowsapplication.accessibility]
stickykeyshotkey=0;
togglekeyshotkey=0;
filterkeyshotkey=0;
stickykeysconfirmation=1;
togglekeysconfirmation=1;
filterkeysconfirmation=1;

[systemsettings]
;r.setres=3840x2160wf; w,f,wf 2560x1440,3840x2160 def 1280x720wf
dp.allowscalabilitygroupstochangeatruntime=0; def 0

[texturestreaming]
poolsizevrampercentage=70; 50 to lower vram usage def 70

[consolevariables]
;info logging stuff
health.loghealthsnapshot=0; def 1
r.d3d12.gpucrashdebuggingmode=0; def 0
r.detectandwarnofbaddrivers=0; def 1
r.gpucrash.collectionenable=0; def 1
r.gpucrashdebugging.aftermath=0; def 1
r.gpucsvstatsenabled=0; def 0
r.materiallogerroronfailure=0; def 0
r.rhicmdbypass=0; def 0
r.shaderpipelinecache.saveboundpsolog=0; def 0
r.skincache.printmemorysummary=0; def 0

;info scaling 1 test
;r.antialiasingmethod=2; 0,1,2,3,4 off,fxaa,taa,msaa,tsr def 4
;r.defaultfeature.antialiasing=2; 0,1,2,3 off,fxaa,taa,msaa def 2
;r.nis.halfprecision=-1; def -1
;r.nis.hdrmode=-1; def -1
;r.nis.sharpness=0; def 0
;r.nis.upscaling=0; def 0
;r.postprocessaaquality=6; 0 off 1,2 fxaa 3,4,5,6 taa def 4
;r.screenpercentage.default=100; def 100
;r.temporalaa.algorithm=1; 0,1 for gen4,gen5 def 1 test
;r.temporalaa.upsampling=1; def 1 test
;r.temporalaa.upscaler=1; def 1
r.dynamicres.operationmode=0; def 0 test
r.fxaa.quality=0; 0,1,2,3,4,5 def 4
r.nis.enable=0; def 0
r.screenpercentage.maxresolution=0; def 0
r.screenpercentage.minresolution=0; def 0
r.secondaryscreenpercentage.gameviewport=0; 83.33,86.66 console scaling def 0 test
r.temporalaa.quality=2; 1,2,3 def 2 test

;info scaling 2 test
r.dynamicres.changepercentagethreshold=2; 1,2 def 2 test
r.dynamicres.cpuboundscreenpercentage=100; def 100 test
r.dynamicres.dynamicframetime.errormarginpercent=5; 5,10 def 10 test
r.dynamicres.dynamicframetime=1; def 1 test
r.dynamicres.frametimebudget=16.6; 16.6,33.3 def 33.3
r.dynamicres.historysize=16; def 16 test
r.dynamicres.maxscreenpercentage=100; def 100
r.dynamicres.minresolutionchangeperiod=8; 4,8 def 8 test
r.dynamicres.minscreenpercentage=100; def 50
r.dynamicres.targetedgpuheadroompercentage=3; 3,10 def 10 test
r.lumen.reflections.temporal=1; def 1 test
r.msaa.compositingsamplecount=1; def 4
r.msaacount=0; def 8
r.refraction.blur.temporalaa=0; def 1 test
r.refraction.blur=0; def 1 test
r.ssr.temporal=1; def 1
r.temporalaa.historyscreenpercentage=100; def 100 test
r.temporalaacurrentframeweight=0.04; def 0.04 test
r.temporalaafiltersize=1; def 1 test
r.temporalaasamples=8; 8,16 def 8 test
r.translucencylightingvolume.temporal=0; def 0
r.tsr.history.samplecount=16; 8,16,32 def 16 test
r.tsr.history.screenpercentage=100; 100,150 def 200 test
r.tsr.history.updatequality=2; def 3
r.tsr.rejectionantialiasingquality=1; def 2
r.tsr.reprojectionfield=1; def 1 test
r.tsr.resurrection=0; def 1
r.tsr.shadingrejection.flickering=1; def 1
r.tsr.velocity.weightclampingsamplecount=4; def 4 test
r.volumetricfog.temporalreprojection=1; def 1
r.water.singlelayer.ssrtaa=1; def 1

;info plugins nvidia ect test
;r.amd.antilag2=0; def 1
;r.fidelityfx.fi.enabled=0; def 0
;r.fidelityfx.fi.overrideswapchaindx12=1; def 1
;r.fidelityfx.fsr.enabled=0; def 0
;r.fidelityfx.fsr2.enabled=0; def 0
;r.fidelityfx.fsr3.enabled=0; def 0
;r.ngx.dlaa.enable=0; def 0
;r.ngx.dlss.autoexposure=1; def 1 test
;r.ngx.dlss.dilatemotionvectors=1; def 1
;r.ngx.dlss.enable=1; def 1
;r.ngx.dlss.preset=7; 7,8,9 k,l,m def 0
;r.streamline.dilatemotionvectors=0; def 0
;r.streamline.dlssg.dynamicresolutionmode=0; def 0
;r.streamline.dlssg.enable=1; def 0 test
;r.streamline.dlssg.framestogenerate=1; def 1
;r.streamline.dlssg.fullscreenmenudetection=0; def 0
;r.streamline.dlssg.retainresourceswhenoff=0; def 0
;r.streamline.taguicoloralpha=0; def 0
;r.streamline.unregisterreflexplugin=1; def 1
;r.xefg.active=0; def 0
;r.xefg.enabled=0; def 0
;r.xefg.overrideswapchain=1; def 1
;r.xell.enabled=0; def 0
;r.xess.enabled=0; def 0
;t.streamline.reflex.auto=0; def 1 test
;t.streamline.reflex.enable=1; def 0
;t.streamline.reflex.handlemaxtickrate=0; def 1 test
;t.streamline.reflex.mode=2; 0,1,2 def 1
r.ngx.dlss.builtindenoiseroverride=-1; def -1
r.ngx.dlss.prefernissharpen=0; 0,1,2 def 1
r.ngx.dlss.quality.auto=0; def 1
r.ngx.dlss.reflections.temporalaa=0; def 1 test
r.ngx.dlss.waterreflections.temporalaa=0; def 0 test
r.ngx.enable=1; def 1
r.ngx.enableotherloggingsinks=0; def 0
r.ngx.loglevel=0; def 1 test
r.ngx.renamengxlogseverities=1; def 1
r.streamline.deepdvc.enable=0; def 0
r.streamline.dlssg.checkstatusperframe=1; def 1 test
r.streamline.initializeplugin=1; def 1
r.streamline.load.deepdvc=0; def 1 test
r.streamline.load.dlssg=1; def 1
r.streamline.load.reflex=1; def 1
r.streamline.logfunctions.loglevel=0; def 0
r.streamline.logfunctions=0; def 0

;info variable rate shading main test
r.vrs.contrastadaptiveshading=0; def 0 test
r.vrs.enable=0; def 0 test
r.vrs.enableimage=0; def 0 test
r.vrs.enablesoftware=0; def 0 test

;info variable rate shading test
r.nanite.softwarevrs=1; def 1
r.vrs.basepass=2; def 2
r.vrs.decals=2; def 2
r.vrs.diffuseindirectandao=0; def 0
r.vrs.lightfunctions=1; def 1
r.vrs.naniteemitgbuffer=2; def 2
r.vrs.reflectionenvironmentsky=2; def 2
r.vrs.ssao=0; def 0
r.vrs.ssr=2; def 2
r.vrs.translucency=1; def 1

;info latency ect test
;r.fullscreenmode=0; 0,1 fullscreen,windowed def 1
;t.maxfps=0; def 0
d3d12.maximumframelatency=1; def 3 test
r.d3d.forcedxc=0; def 0
r.d3d11.useallowtearing=1; def 0
r.d3d12.useallowtearing=1; def 1
r.finishcurrentframe=0; 1 for latency cost too much def 0
r.gtsynctype=0; 2,1,0 def 0 test
r.numbufferedocclusionqueries=1; def 1 test
r.oneframethreadlag=1; 0 for latency cost too much def 1
r.vsync=0; def 0
rhi.maximumframelatency=1; def 3 test
rhi.syncinterval=0; 1,0 def 1 test
rhi.syncslackms=0; def 10
t.overridefps=0; def 0
t.unsteadyfps=0; def 0

;info virtual texture test
r.vt.anisotropicfiltering=1; def 0
r.vt.maxanisotropy=8; 2,4,8 for performance def 8

;info grass and foliage test
;foliage.minimumscreensize=0.000005; 0.000015,0.000005 for performance def 0.000005 test
;foliage.minlod=-1; def -1
;foliage.minocclusionqueriespercomponent=6; def 6
;grass.disabledynamicshadows=0; def 0 test
;grass.tickinterval=1; def 1
foliage.culldistancescale=1; 0.7,0.85,1 for performance def 1
foliage.densityscale=0.6; 0.6,0.7,1 for performance def 1
grass.culldistancescale=1; 0.7,0.85,1 for performance def 1
grass.densityscale=0.6; 0.6,0.7,1 for performance def 1
r.grass.densityqualitylevel=-1; def -1 test

;info quality customize test
;r.bloom.screenpercentage=50; 50,100 def 50
;r.bloomquality=4; def 5
;r.chaos.reflectioncapturestaticsceneonly=1; def 1
;r.defaultbackbufferpixelformat=4; def 4 test
;r.diffuseindirect.halfres=1; def 1
;r.disabledistortion=0; def 0
;r.emitter.fastpoolenable=1; def 0 test
;r.emitter.fastpoolmaxfreesize=2097152; 2097152,4194304 def 2097152 test
;r.emitterspawnratescale=0.5; 0.125,0.25,0.5,1 for performance def 1
;r.filter.loopmode=0; def 0
;r.lightshaftdownsamplefactor=2; def 2
;r.lightshaftquality=1; 0,1 def 1
;r.refraction.offsetquality=1; def 1
;r.tessellationadaptivepixelspertriangle=48; 999999,48 for performance def 48
;r.tonemapper.mergewithupscale.mode=0; def 0
;r.tonemapper.quality=5; 0,2,4,5 def 5
;r.translucency.autobeforedof=0.5; 0,0.5,1 def 0.5 test
;r.viewdistancescale=1; 0.8,1 for performance def 1 test
fx.niagaraallowruntimescalabilitychanges=1; def 1
r.filmgrain=0; def 1
r.filter.sizescale=1; 0.6,0.7,0.8,1 def 1
r.irisnormal=0; def 0
r.lightmaxdrawdistancescale=1; def 1 test
r.maxanisotropy=16; 0,4,8 for performance def 8
r.minroughnessoverride=0; experimental def 0
r.minscreenradiusforlights=0.02; 0.12,0.1,0.08,0.06,0.05,0.04,0.03,0.015 for performance def 0.03 test
r.reflectioncapturesupersamplefactor=1; def 1
r.scenecolorfringe.max=0; def -1
r.scenecolorfringequality=0; 0,1 def 1
r.ssr.halfresscenecolor=1; 1 for performance def 0 test
r.translucencylightingvolume.blur=1; def 1 test
r.translucencylightingvolume.dim=48; 24,32,48,64 def 64 test
r.translucencylightingvolumedim=48; 32,48,64 for performance def 64
r.translucencyvolumeblur=1; def 1
r.upscale.quality=3; 0,1,2,3,4 def 3
r.water.singlelayer.refractiondownsamplefactor=1; 2,1 def 1
r.water.singlelayer.tiledcomposite=1; def 1

;info dof test
r.depthoffieldquality=0; 0,1,2,3,4 for performance def 2 test
;
r.depthoffield.depthblur.amount=1; def 1
r.depthoffield.depthblur.resolutionscale=1; def 1
r.depthoffield.depthblur.scale=1; def 1
r.depthoffield.maxsize=100; def 100
r.depthoffield.nearblursizethreshold=0.01; def 0.01
;
r.dof.kernel.maxbackgroundradius=0.0006; 0.012,0.025 def 0.025 test
r.dof.kernel.maxforegroundradius=0; 0.012,0.025 def 0.025 test
;
r.dof.taa.cocbilateralfilterstrength=0; def 0 test
r.dof.temporalaaquality=1; def 1 test
;
r.dof.gather.accumulatorquality=1; 0,1 def 1
r.dof.gather.enablebokehsettings=0; 0,1 def 1 test
r.dof.gather.postfiltermethod=0; 0,1,2 def 1
r.dof.gather.resolutiondivisor=2; 2,1 def 2
r.dof.gather.ringcount=4; 3,4,5 def 4
;
r.dof.recombine.enablebokehsettings=0; 0,1 def 1 test
r.dof.recombine.minfullresblurradius=0.1; def 0.1
r.dof.recombine.quality=0; 0,1,2 def 2 test
;
r.dof.scatter.backgroundcompositing=0; 0,1,2 def 2
r.dof.scatter.enablebokehsettings=0; 0,1 def 1 test
r.dof.scatter.foregroundcompositing=0; 0,1 def 1
r.dof.scatter.maxspriteratio=0.1; 0.04,0.1,0.25 def 0.1
r.dof.scatter.mincocradius=3; def 3
r.dof.scatter.neighborcomparemaxcolor=10; def 10

;info vsm test
;r.shadow.virtual.cache.forceinvalidatedirectional=0; 1,0 def 0
;r.shadow.virtual.cache.maxmaterialpositioninvalidationrange=2500; 2500 def -1 test
;r.shadow.virtual.cache=1; def 1
;r.shadow.virtual.distantlightmode=1; def 1
;r.shadow.virtual.nonnanite.usehzb=2; def 2 test
;r.shadow.virtual.usefarshadowculling=1; def 1 test
;r.shadow.virtual.usehzb=2; def 2 test
r.shadow.virtual.cache.staticseparate=1; def 1
r.shadow.virtual.maxphysicalpages=4096; 512,1024,2048,4096,8192 def 4096
r.shadow.virtual.onepassprojection=1; 1 for performance def 1
r.shadow.virtual.resolutionlodbiasdirectional=-0.5; 0,-0.5,-0.75,-1,-1.5 for performance def -1.5 test
r.shadow.virtual.resolutionlodbiasdirectionalmoving=-0.5; 0,-0.5,-0.75,-1,-1.5 for performance def -1.5 test
r.shadow.virtual.resolutionlodbiaslocal=1; 1,0 def 0 test
r.shadow.virtual.resolutionlodbiaslocalmoving=1; 2,1,0 def 1 test
r.shadow.virtual.screenraylength=0.015; 0.0075 def 0.015 test
r.shadow.virtual.smrt.adaptiveraycount=1; def 1 test
r.shadow.virtual.smrt.raycountdirectional=1; 0,4,8,16 def 8 test
r.shadow.virtual.smrt.raycountlocal=8; 0,4,8,16 def 8 test
r.shadow.virtual.smrt.samplesperraydirectional=1; 1,2,4,8 def 4 test
r.shadow.virtual.smrt.samplesperrayhair=1; def 1
r.shadow.virtual.smrt.samplesperraylocal=2; 1,2,4,8 def 4 test
r.shadow.virtual.smrt.texelditherscaledirectional=5; def 2 test
r.shadow.virtual.smrt.texelditherscalelocal=5; def 2 test
r.shadow.virtual.translucentquality=0; 0 for performance def 0 test

;info shadow test
;r.capsuleshadows=0; def 1 test
;r.capsuleshadowsfullresolution=0; def 0
;r.contactshadows.standalone.method=0; def 0
;r.contactshadows=1; def 1
;r.d3d12.shadowdepth32bit=0; 0 for performance def 0
r.dffullresolution=0; 0,1 def 0
r.heightfieldshadowing=0; def 0 test
r.hfshadowquality=2; 0,1,2,3 def 2 test
r.shadow.denoiser=2; def 2
r.shadow.filtermethod=0; def 0
r.shadow.pointlightdepthbias=0.02; 0.005 def 0.02 test
r.shadow.unbuiltpreviewingame=0; def 1

;info sub surface scattering test
;r.sss.checkerboard.neighborsssvalidation=0; def 0
;r.sss.halfres.forceseparable=1; def 1 test
;r.sss.separateddiffuse.supported=1; def 0 test
r.sss.checkerboard=2; 1,2,0 for performance def 2
r.sss.halfres=1; 1,0 for performance def 0
r.sss.quality=-1; 0,-1,1 for performance def 0
r.sss.sampleset=1; 0,1,2 for performance def 2
r.sss.scale=1; 0,0.75,1 def 1

;info motionblur test
r.blurgbuffer=0; 0,-1 def -1 test
r.defaultfeature.motionblur=0; def 1 test
r.fastblurthreshold=100; 0,3,7,16,100 def 7 test
r.motionblur.allowexternalvelocityflatten=1; def 1
r.motionblur.amount=-1; def -1 test
r.motionblur.halfresgather=0; 1,0 def 0
r.motionblur.halfresinput=1; def 1
r.motionblur.max=-1; def -1 test
r.motionblur.scale=1; def 1 test
r.motionblur.targetfps=-1; def -1
r.motionblur2ndscale=1; def 1
r.motionblurquality=0; 0,1,2,3,4 def 3 test
r.motionblurscatter=1; 0,1 def 0 test
r.motionblurseparable=1; 0,1 def 0 test

;info cloud test
;r.skylight.realtimereflectioncapture.timeslice.skycloudcubefaceperframe=2; 2,6 def 6 test
;r.supportcloudshadowonforwardlittranslucent=0; def 0
;r.volumetriccloud.disablecompute=0; def 0 test
;r.volumetriccloud.shadowmap.lightdistanceoverride=0; def 0
;r.volumetriccloud=1; 0,1 for performance def 1
r.volumetriccloud.distancetosamplemaxcount=23; 30,25,23,20 def 15 test
r.volumetriccloud.enableatmosphericlightssampling=1; def 1
r.volumetriccloud.enabledistantskylightsampling=1; def 1
r.volumetriccloud.enablelocallightssampling=0; 0 for performance 1 is experimental def 0
r.volumetriccloud.reflectionraysamplemaxcount=20; 2,10,20,40 def 80 test
r.volumetriccloud.shadow.reflectionraysamplemaxcount=6; 2,4,6,12 def 24 test
r.volumetriccloud.shadow.viewraysamplemaxcount=6; 2,4,6,8 def 80 test
r.volumetriccloud.shadowmap.maxresolution=64; 64,128 def 2048 test
r.volumetriccloud.shadowmap.raysamplemaxcount=10; 10,12 def 128 test
r.volumetriccloud.shadowmap.spatialfiltering=1; 0,1,2,3,4 def 1
r.volumetriccloud.shadowmap=1; 0 for performance def 1 test
r.volumetriccloud.skyao=0; def 1
r.volumetriccloud.stepsizeonzeroconservativedensity=2; 4,2 def 1 test
r.volumetriccloud.viewraysamplemaxcount=256; 128,256,768 def 768 test

;info fog test
;r.fog=1; def 1
;r.localfogvolume.applyontranslucent=0; def 0 test
;r.localfogvolume.renderduringheightfogpass=1; def 0 test
;r.localfogvolume.renderintovolumetricfog=0; def 1 test
;r.localfogvolume=0; 0 for performance def 1 test
;r.supportexpfogmatchesvolumetricfog=0; def 0
;r.supportlocalfogvolumes=0; def 1 test
;r.volumetricfog.distanceoverride=15000; 10000,12000,15000 is 100m,120m,150m def -1 test
;r.volumetricfog.gridpixelsize=20; 32,24,20,16,8 for performance def 8
;r.volumetricfog.gridsizez=96; 64,96,128 for performance def 128
;r.volumetricfog.injectshadowedlightsseparately=1; def 1 test
;r.volumetricfog.lightsoftfading=0; def 1 test
;r.volumetricfog=1; 0,1 for performance def 1
r.volumetricfog.conservativedepth=1; 1 is experimental def 0 test
r.volumetricfog.depthdistributionscale=32; 16,32 def 32 test
r.volumetricfog.emissive=1; 0 for performance def 1 test
r.volumetricfog.historymisssupersamplecount=4; 2,4,8 for performance def 4 test
r.volumetricfog.historyweight=0.95; 0.9,0.95,0.98 def 0.9 test
r.volumetricfog.upsamplejittermultiplier=0; 0 for performance def 0
r.water.singlelayer.underwaterfogwhencameraisabovewater=0; def 0

;info sky test
;r.forwardshading.forceskylightcubemapblending=0; def 0
;r.skyspecularocclusionstrength=1; def 1 test
;r.supportskyatmosphere=1; def 1
;r.supportskyatmosphereaffectsheightfog=1; def 1
;r.supportstationaryskylight=0; def 1 test
r.skyatmosphere.aerialperspectivelut.depth=48; def 96 test
r.skyatmosphere.aerialperspectivelut.depthresolution=16; 8,16,32 def 16 test
r.skyatmosphere.aerialperspectivelut.fastapplyonopaque=1; def 1 test
r.skyatmosphere.aerialperspectivelut.samplecountmaxperslice=2; 1,2,4,8 def 4 test
r.skyatmosphere.aerialperspectivelut.width=16; def 32 test
r.skyatmosphere.fastskylut.samplecountmax=64; 16,32,64 for performance def 128
r.skyatmosphere.fastskylut.samplecountmin=4; 1,2,4 for performance def 4
r.skyatmosphere.fastskylut=1; def 1 test
r.skyatmosphere.lut32=0; 0 for performance def 0
r.skyatmosphere.multiscatteringlut.highquality=0; 0 for performance def 0
r.skyatmosphere.multiscatteringlut.samplecount=15; def 15
r.skyatmosphere.samplecountmax=64; 16,32,64 for performance def 128
r.skyatmosphere.samplecountmin=4; 1,2,4 for performance def 4
r.skyatmosphere.transmittancelut.samplecount=10; def 10
r.skyatmosphere.transmittancelut.usesmallformat=0; 1 for performance def 0 test
r.skylight.realtimereflectioncapture=1; def 1 test
r.skylightintensitymultiplier=1; 0.8 def 1 test

;info streaming test
r.streaming.amortizecputogpucopy=0; def 0
r.streaming.boost=1; def 1
r.streaming.fullyloadmeshes=0; def 0
r.streaming.fullyloadusedtextures=0; def 0
r.streaming.limitpoolsizetovram=0; 0 to manually set poolsize def 0
r.streaming.maxeffectivescreensize=0; def 0
r.streaming.maxnumtexturestostreamperframe=0; def 0
r.streaming.mipbias=0; 1 for performance def 0
r.streaming.poolsize.vrampercentageclamp=1024; def 1024
r.streaming.poolsizeformeshes=-1; def -1
r.streaming.useallmips=0; def 0
r.streaming.usefixedpoolsize=0; def 0
r.streaming.usepertexturebias=1; def 1 test

;info nanite main test
;r.nanite=1; def 1 test
r.nanite.allowtessellation=0; def 0 test
r.nanite.tessellation=0; def 0 test

;info nanite test
;r.nanite.allowmaskedmaterials=1; def 1 test
;r.nanite.allowprogrammabledistances=1; def 1 test
;r.nanite.allowskinnedmeshes=1; def 1 test
;r.nanite.allowsplinemeshes=1; def 1 test
;r.nanite.allowworkgraphmaterials=0; def 0
;r.nanite.coarsemeshstreaming=1; def 0 test
;r.nanite.coarsestreamingmeshmemorypoolsizeinmb=200; def 200
r.nanite.computerasterization=1; 1 for performance def 1 test
r.nanite.decompressdepth=0; 1 for performance def 0 test
r.nanite.dicingrate=5; 5,4,2 for performance def 2 test
r.nanite.maxcandidateclusters=8388608; 2097152,4194304,8388608 def 16777216 test
r.nanite.maxcandidatepatches=1048576; 1048576 def 2097152 test
r.nanite.maxnodes=1048576; 524288,1048576 def 2097152 test
r.nanite.maxpixelsperedge=2; 3,2,1 def 1 test
r.nanite.maxvisibleclusters=2097152; 1048576,2097152 def 4194304 test
r.nanite.maxvisiblepatches=1048576; 524288,1048576 def 2097152 test
r.nanite.meshshaderrasterization=1; gpu dependent def 1 test
r.nanite.proxyrendermode=0; def 0
r.nanite.showunsupportederror=0; def 1 test
r.nanite.streaming.dynamicallygrowallocations=1; def 1 test
r.nanite.streaming.imposters=0; def 1 test
r.nanite.streaming.maxpageinstallsperframe=128; 256,512 def 128 test
r.nanite.streaming.maxpendingpages=128; 256,512 def 128 test
r.nanite.streaming.numinitialimposters=2048; def 2048
r.nanite.streaming.numinitialrootpages=2048; def 2048
r.nanite.viewmeshlodbias.min=-2; def -2
r.nanite.viewmeshlodbias.offset=0; def 0

;info hairstrands test
r.hairstrands.deepshadow.supersampling=0; def 0
r.hairstrands.interpolation.usesingleguide=1; 1,0 for performance def 1 test
r.hairstrands.rasterizationscale=0.5; def 0.5
r.hairstrands.scatterscenelighting=1; def 1 test
r.hairstrands.skyao.samplecount=4; 2,4 def 4 test
r.hairstrands.skyao=0; 0,1 def 1 test
r.hairstrands.skylighting.integrationtype=2; def 2
r.hairstrands.skylighting.samplecount=16; def 16
r.hairstrands.skylighting.screentraceocclusion=0; def 0 test
r.hairstrands.strands.interpolation.forcesingleguide=1; def 1 test
r.hairstrands.velocityrasterizationscale=1; def 1.5 test
r.hairstrands.visibility.msaa.sampleperpixel=1; 1,2,4 for performance def 4
r.hairstrands.visibility.ppll=0; def 0
r.hairstrands.voxelization.virtual.voxelworldsize=0.3; def 0.3

;info lumenscene and aoglobaldistancefield
;r.lumenscene.directlighting.updatefactor=64; 128,64,32 def 32 test
;r.lumenscene.radiosity.hemisphereproberesolution=3; 3,4 def 4 test
;r.lumenscene.radiosity.probespacing=8; 8,4 for performance def 4 test
;r.lumenscene.radiosity.updatefactor=128; 128,96,64 def 64 test
r.aoglobaldistancefield.fastcameramode=0; def 0
r.aoglobaldistancefield.minmeshsdfradius=30; 30,20 def 20 test
r.aoglobaldistancefield.recacheclipmapswithpendingstreaming=1; def 1
r.lumenscene.directlighting.maxlightspertile=8; 2,4,8 def 8 test
r.lumenscene.globalsdf.clipmapextent=2500; 1000,1750 def 2500 test
r.lumenscene.globalsdf.coveredexpandsurfacescale=1; def 1
r.lumenscene.globalsdf.mixedvegetationcoveragethreshold=0.15; 0.15,0.25,0.35 def 0.25 test
r.lumenscene.globalsdf.notcoveredexpandsurfacescale=0.7; 0.6,0.7 def 0.6 test
r.lumenscene.globalsdf.twosideddistancebias=-4; -4,-3 def -2 test
r.lumenscene.radiosity.probeocclusion=1; def 1
r.lumenscene.radiosity.temporal.maxframesaccumulated=4; def 4 test
r.lumenscene.radiosity.temporal=1; def 1 test
r.lumenscene.surfacecache.cardcapturerefreshfraction=0.125; 0 def 0.125
r.lumenscene.surfacecache.cardmaxresolution=256; 64,256 def 512 test
r.lumenscene.surfacecache.cardmaxtexeldensity=0.2; 0.05,0.1 for performance def 0.2 test
r.lumenscene.surfacecache.cardminresolution=2; 1,2 for performance def 4 test
r.lumenscene.surfacecache.cardtexeldensityscale=100; 25 def 100 test
r.lumenscene.surfacecache.meshcardsmergecomponents=1; def 1

;info screenprobegather test
r.lumen.screenprobegather.adaptiveprobeallocationfraction=0.4; 0.2,0.3,0.4 for performance def 0.5 test
r.lumen.screenprobegather.downsamplefactor=16; 32,16 for performance def 16
r.lumen.screenprobegather.extraambientocclusion.exponent=1; def 1 test
r.lumen.screenprobegather.extraambientocclusion.maxdistanceworldspace=200; def 200 test
r.lumen.screenprobegather.extraambientocclusion=0; def 0 test
r.lumen.screenprobegather.fullresolutionjitterwidth=1; def 1
r.lumen.screenprobegather.hairstrands.screentrace=0; def 0
r.lumen.screenprobegather.hairstrands.voxeltrace=1; def 1 test
r.lumen.screenprobegather.importancesample=1; def 1
r.lumen.screenprobegather.integratedownsamplefactor=1; 2,1 for performance def 1 test
r.lumen.screenprobegather.irradianceformat=0; 1,0 def 0 test
r.lumen.screenprobegather.materialao=1; def 1 test
r.lumen.screenprobegather.maxrayintensity=40; 3,10 def 40 test
r.lumen.screenprobegather.maxroughnesstoevaluateroughspecular=0.6; 0.2,0.4,0.6 for performance def 0.8 test
r.lumen.screenprobegather.maxroughnesstoevaluateroughspecularforfoliage=0.6; 0.2,0.4,0.6 for performance def 0.8 test
r.lumen.screenprobegather.numadaptiveprobes=8; 16,8 def 8 test
r.lumen.screenprobegather.radiancecache.gridresolution=48; 24,48 def 48
r.lumen.screenprobegather.radiancecache.numframestokeepcachedprobes=8; 32,16 def 8 test
r.lumen.screenprobegather.radiancecache.numprobestotracebudget=200; 100,150,200,300 for performance def 300 test
r.lumen.screenprobegather.radiancecache.proberesolution=32; 8,16,32 def 32 test
r.lumen.screenprobegather.radiancecache=1; def 1
r.lumen.screenprobegather.screentraces.hzbtraversal.fullresdepth=1; def 1
r.lumen.screenprobegather.screentraces.hzbtraversal.skipfoliagehits=1; def 1
r.lumen.screenprobegather.screentraces.hzbtraversal.skiphairhits=1; def 1
r.lumen.screenprobegather.screentraces.hzbtraversal=1; def 1 test
r.lumen.screenprobegather.shortrangeao.applyduringintegration=0; def 0 test
r.lumen.screenprobegather.shortrangeao.hairscreentrace=0; def 0
r.lumen.screenprobegather.shortrangeao.hairvoxeltrace=1; def 1 test
r.lumen.screenprobegather.shortrangeao.temporal=1; def 1
r.lumen.screenprobegather.spatialfilterhalfkernelsize=1; def 1
r.lumen.screenprobegather.spatialfiltermaxradiancehitangle=10; 20 def 10 test
r.lumen.screenprobegather.spatialfilternumpasses=4; 4,5 def 3 test
r.lumen.screenprobegather.spatialfilterpositionweightscale=1000; def 1000
r.lumen.screenprobegather.spatialfilterprobes=1; def 1
r.lumen.screenprobegather.stochasticinterpolation=0; 1,0 def 0 test
r.lumen.screenprobegather.temporal.distancethreshold=0.02; 0.01,0.02,0.03 def 0.005 test
r.Lumen.ScreenProbeGather.Temporal.MaxFastUpdateModeAmount=0.9; def 0.9
r.lumen.screenprobegather.temporal.maxframesaccumulated=15; 15 def 10 test
r.lumen.screenprobegather.temporal=1; def 1
r.lumen.screenprobegather.temporalfilterprobes=1; 0 for performance def 0 test
r.lumen.screenprobegather.tracingoctahedronresolution=8; 8,16 def 8 test
r.lumen.screenprobegather.twosidedfoliagebackfacediffuse=1; 0,1 for performance def 1 test

;info lumen reflections test
;r.lumen.reflections.contrast=1; def 1
;r.lumen.reflections.distantscreentraces.depththreshold=2; def 2
;r.lumen.reflections.distantscreentraces.maxtracedistance=200000; def 200000
r.lumen.reflections.bilateralfilter.numsamples=4; def 4
r.lumen.reflections.bilateralfilter.spatialkernelradius=0.001; def 0.001 test
r.lumen.reflections.bilateralfilter=1; def 1
r.lumen.reflections.distantscreentraces=0; 0 for performance def 1 test
r.lumen.reflections.downsamplecheckerboard=0; def 0 test
r.lumen.reflections.downsamplefactor=1; 2,1 for performance def 1 test
r.lumen.reflections.hierarchicalscreentraces.historydepthtestrelativethickness=0.01; def 0.01
r.lumen.reflections.hierarchicalscreentraces.maxiterations=50; 64 def 50 test
r.lumen.reflections.hierarchicalscreentraces.minimumoccupancy=0; def 0
r.lumen.reflections.hierarchicalscreentraces.relativedepththickness=0.005; 0.0025,0.01 def 0.005 test
r.lumen.reflections.hiressurface=1; 0 for performance def 1
r.lumen.reflections.maxbounces=0; 0,1,2 to 8 to 64 for performance def 0 test
r.lumen.reflections.maxrayintensity=3; 3,10,40 def 100 test
r.lumen.reflections.maxroughnesstotrace=0.35; 0.1,0.3,0.35,0.4 for performance def -1 test
r.lumen.reflections.maxroughnesstotraceclamp=0.35; 0.1,0.3,0.35,0.4 for performance def 1 test
r.lumen.reflections.maxroughnesstotraceforfoliage=0; 0,0.1,0.3 for performance def 0.4 test
r.lumen.reflections.radiancecache=1; def 0 test
r.lumen.reflections.roughnessfadelength=0.1; def 0.1
r.lumen.reflections.samplescenecolornormaltreshold=85; 0,180 def 85 test
r.lumen.reflections.samplescenecolorrelativedepththickness=0.05; def 0.05
r.lumen.reflections.screenspacereconstruction.minweight=0; 1,0 def 0 test
r.lumen.reflections.screenspacereconstruction.numsamples=5; 3,5 def 5 test
r.lumen.reflections.screenspacereconstruction.tonemapmode=0; 0,1 def 0 test
r.lumen.reflections.screenspacereconstruction.tonemapstrength=0; 0,1 def 0 test
r.lumen.reflections.screenspacereconstruction=1; def 1 test
r.lumen.reflections.smoothbias=0; def 0 test
r.lumen.reflections.specularscale=1; def 1

;info translucencyvolume test
r.lumen.translucencyvolume.enddistancefromcamera=8000; def 8000 test
r.lumen.translucencyvolume.gridpixelsize=64; 128,64,32 for performance def 32 test
r.lumen.translucencyvolume.radiancecache.gridresolution=24; 12,24 def 24 test
r.lumen.translucencyvolume.radiancecache.nummipmaps=3; 1,2,3 def 3 test
r.lumen.translucencyvolume.radiancecache.numprobestotracebudget=70; 30,70,100,125,150,175,200 def 200 test
r.lumen.translucencyvolume.radiancecache.probeatlasresolutioninprobes=128; def 128
r.lumen.translucencyvolume.radiancecache.proberesolution=8; def 8
r.lumen.translucencyvolume.radiancecache=1; def 1
r.lumen.translucencyvolume.spatialfilter.mode=1; def 1
r.lumen.translucencyvolume.spatialfilter.numpasses=2; def 2
r.lumen.translucencyvolume.spatialfilter.samplecount=3; def 3
r.lumen.translucencyvolume.spatialfilter.standarddeviation=5; def 5
r.lumen.translucencyvolume.spatialfilter=1; 0,1,2 def 1 test
r.lumen.translucencyvolume.tracingoctahedronresolution=2; 1,2,3 def 3

;info async chaos physics, body initialization test
p.chaos.asyncphysicsstatetask.timebudgetms=5; def 0 test
p.chaos.enableasyncinitbody=1; 1 is experimental def 0 test
p.skeletalmeshcomponent.enableasyncinitbody=1; def 0 test

;info async raytracing test
;r.raytracing.asyncbuild=1; def 0 test
r.raytracing.nonblockingpipelinecreation=1; def 1

;info async lumen test
r.lumen.asynccompute=1; def 1
r.lumen.diffuseindirect.asynccompute=1; def 1 test
r.lumen.reflections.asynccompute=0; def 0 test
r.lumenscene.lighting.asynccompute=1; def 1 test

;info async megalights test
r.megalights.asynccompute.generatesamples=0; def 0
r.megalights.asynccompute.volume=0; def 0
r.stochasticlighting.asynccompute=1; 0,1,2 def 1

;info async default test
;allowasyncrenderthreadupdates=1; def 1 test
;allowasyncrenderthreadupdatesduringgamethreadupdates=1; def 1 test
;d3d12.asyncdeferreddeletion=1; def 1 test
;fx.niagara.allowasyncworktoendofframe=1; def 1 test
;fx.niagara.allowdeferredreset=1; def 1 test
;fx.niagara.allowvisibilitycullingfordynamicbounds=1; def 1 test
;fx.niagara.asyncgputrace.globalsdfenabled=1; def 1 test
;fx.niagara.compilevalidatemode=1; def 1 test
;fx.niagara.datachannels.allowasyncload=1; def 1 test
;fx.niagara.datachannels.blockasyncloadonuse=1; def 1 test
;fx.niagara.delayscriptasyncoptimization=1; def 1 test
;fx.niagara.solo.allowasyncworktoendofframe=1; def 1 test
;fx.niagara.systemsimulation.allowasync=1; def 1 test
;p.useasyncinterpolation=1; def 1 test
;r.ambientocclusion.asynccomputebudget=1; def 1 test
;r.aoasyncbuildqueue=1; def 1 test
;r.asynccachematerialuniformexpressions=1; def 1 test
;r.asynccachemeshdrawcommands=1; def 1 test
;r.asynccreatelightprimitiveinteractions=1; def 1 test
;r.asyncpipelinecompile=1; def 1 test
;r.bloom.asynccompute=1; def 1 test
;r.d3d12.allowasynccompute=1; def 1 test
;r.d3d12.allowpayloadmerge=1; def 1 test
;r.exrreadergpu.useuploadheap=1; def 1 test
;r.landscapeuseasynctasksforlodcomputation=1; def 1 test
;r.localfogvolume.tilecullinguseasync=1; def 1 test
;r.meshcardrepresentation.async=1; def 1 test
;r.nanite.asyncrasterization=1; def 1 test
;r.nanite.materialbuffers.asyncupdates=1; def 1 test
;r.nanite.streaming.async=1; def 1 test
;r.nanite.streaming.asynccompute=1; def 1 test
;r.rdg.asynccompute=1; def 1 test
;r.rdg.paralleldestructions=1; def 1 test
;r.rdg.parallelsetup=1; def 1 test
;r.sceneculling.async.query=1; def 1 test
;r.sceneculling.async.update=1; def 1 test
;r.stencillodmode=2; def 2 test
;r.streaming.useasyncrequestsforddc=1; def 1 test
;r.substrate.asyncclassification=1; def 1 test
;r.tsr.asynccompute=2; def 2 test
;r.uniformexpressioncacheasyncupdates=1; def 1 test
;r.vt.asyncpagerequesttask=1; def 1 test

;info async non default test
;r.dfshadowasynccompute=1; def 0 test
;r.enableasynccomputetranslucencylightingvolumeclear=1; def 0 test
;r.scenedepthhzbasynccompute=1; def 0 test
;r.skyatmosphereasynccompute=1; def 0 test

;info async non default test (caution)
;fx.batchasync=1; def 0 test
;grass.grassmap.useasyncfetch=1; def 0 test
;r.nanite.asyncrasterization.shadowdepths=1; def 0 test
;r.postprocessing.forceasyncdispatch=1; def 0 test
;r.shadow.shadowmapsrenderearly=1; def 0 test
;r.volumetricrendertarget.preferasynccompute=1; def 0 test
```

---

#### open/create Input.ini and copy pasta %localappdata% (make read only unless it exist with code in it)

```ini
[/script/engine.inputsettings]
baltentertogglesfullscreen=1;
benablemousesmoothing=0;
bf11togglesfullscreen=0;
bviewaccelerationenabled=0;

;info optional input
buttonrepeatdelay=0.1;
doubleclicktime=0.01; def 0.1 test
initialbuttonrepeatdelay=0.1; def 0.2 test
```

---

#### ect

```ini
;info upscaling to use
2560x1440 use 58%,67%,70%,77% for performance (dlss/taau/tsr/cas/fsr/xess/pssr/nis/is)
3328x1872 use 50%,58%,67%,70%,77% for performance (dlss/taau/tsr/cas/fsr/xess/pssr/nis/is)
3840x2160 use 33%,50%,58%,67%,70%,77% for performance (dlss/taau/tsr/cas/fsr/xess/pssr/nis/is)

;info repak.bat method
zzz_inimods\engine\config\windows\windowsengine.ini
zzz_inimods\engine\config\windows\windowsinput.ini
```

---

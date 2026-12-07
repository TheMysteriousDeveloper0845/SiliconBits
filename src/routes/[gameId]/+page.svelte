<script lang="ts">
  import { onMount } from 'svelte';

	const { data }: {data: {gameId:string, title:string, description: string, jsLoc: string}} = $props();
  
  let onMountDone = $state(false);
  $effect(() => {
    //@ts-ignore
    if (onMountDone) (adsbygoogle = window.adsbygoogle || []).push({});
  });
  onMount(()=> {
    //@ts-ignore
    const curCanvas: HTMLCanvasElement = document.getElementById("canvas");
    const origGetContext = curCanvas.getContext.bind(curCanvas);
    curCanvas.getContext = ((type: string, attrs?: any) => {
      if (type === 'webgl' || type === 'webgl2') attrs = { ...attrs, alpha: false };
      return origGetContext(type as any, attrs);
    }) as typeof curCanvas.getContext;
    
    //@ts-ignore
    window.Module = {canvas: curCanvas};
    const script = document.createElement('script');
    script.src = data.jsLoc;
    document.body.appendChild(script);
    document.title = data.title;

    curCanvas.addEventListener('keydown', (e) => e.preventDefault());
    curCanvas.focus();

    onMountDone = true;

    return () => window.location.reload();
  });

</script>

<section id="gamearea">
  <section id="gameContainer">
    <canvas id="canvas" tabindex="0" oncontextmenu={(event)=>event!.preventDefault()}></canvas>
  </section>
  <aside id="descriptionSec">
    <h2>{data.title}</h2>
    <div>{@html data.description}</div>
  </aside>
</section>

<section style="width: 100%; padding: 20px 0px">
  <div id="adcontainer">
    <ins 
      class="adsbygoogle"
      style="display:block; text-align:center;"
      data-ad-layout="in-article"
      data-ad-format="fluid"
      data-ad-client="ca-pub-4860967711062471"
      data-ad-slot="6823528647">
    </ins>
  </div>
</section>

<style>
  #gamearea{
    padding: 20px;
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    column-gap: 20px;

    #gameContainer{
      box-sizing: border-box;
      flex: 0 1 auto;
      min-width: 0;
      max-width: 100%;

      #canvas{
        display: block;
        max-width: 100%;
        height: auto;

        &:focus{
          outline: none;
        }
      }
    }
    #descriptionSec{
      flex: 1 1 200px;
      margin: 10px;
      padding: 5px;
      height: 100%;
      border: solid 2px black;
      min-width: 200px;
      background-color: #666;

      h2 {
        margin: 10px 0px 15px 0px;
        font-size: 30px;
      }

      div {
        font-size: 20px;

        :global(p) {
          margin: 10px 0px;
        }

        :global(ul) {
          margin: 10px 0px 15px 0px;
        }
      }
    }
  }

  #adcontainer{
    background-color: #333;
    border: black 2px solid;
    margin: 0px auto;
    overflow-x: auto;
    max-width: 95%;
    min-height: 100px;
  }
</style>
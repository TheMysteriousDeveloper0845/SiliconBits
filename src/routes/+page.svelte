<script>
  import { getGameIds } from "$lib/gameData";
  import GameCard from "$lib/gameCard.svelte";
  import { onMount } from "svelte";

  const gameIds = getGameIds();
  console.clear();

  onMount(() => {
    //@ts-ignore
    (adsbygoogle = window.adsbygoogle || []).push({});
  });
</script>

<svelte:head>
  <title>Silicon Bits</title> 
</svelte:head>

<div id="selectionAndAsideContainer">
  <section id="gameSelection">
    {#each gameIds as i}
      <GameCard gameId={i}/>
    {/each}
  </section>
  <aside>
    <ins 
      class="adsbygoogle"
      style="display:block"
      data-ad-client="ca-pub-4860967711062471"
      data-ad-slot="1515076236"
      data-ad-format="auto"
      data-full-width-responsive="true"
    ></ins>
  </aside>
</div>

<style>
  #selectionAndAsideContainer{
    display: grid;
    grid-template-columns: auto 200px;
    align-items: start;

    #gameSelection{
      display: flex;
      flex-flow: row wrap;
      justify-content: flex-start;
    }
    aside{
      min-height: calc(100vh -100px); /*100px is header height*/
      background-color: #333;
      border: black 2px solid;
      width: 160px;
      max-width: 160px;
      margin: 20px;
      box-sizing: border-box;
      overflow-x: auto;
    }
  }
</style>
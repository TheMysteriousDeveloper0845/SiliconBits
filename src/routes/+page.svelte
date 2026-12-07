<script lang="ts">
  import { getGameIds, isMobilePossible } from "$lib/gameData";
  import GameCard from "$lib/gameCard.svelte";
  import { onMount, tick } from "svelte";

  const gameIds = getGameIds();
  console.clear();

  let isMobile = $state(true);
  let onMountDone = $state(false);
  $effect(() => {
    //@ts-ignore
    if (onMountDone) (adsbygoogle = window.adsbygoogle || []).push({});
  });
  onMount(() => {
    const media = window.matchMedia('(max-width: 767px)');
    isMobile = media.matches;
    const update = (e: MediaQueryListEvent) => isMobile = e.matches;
    media.addEventListener('change', update);
    onMountDone = true;

    return () => media.removeEventListener('change', update);
  });
</script>

<svelte:head>
  <title>Silicon Bits</title> 
</svelte:head>

<div id="selectionAndAdContainer">
  {#if !isMobile}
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
  {:else}
    <section id="gameSelection">
      {#each gameIds as i}
        {#if isMobilePossible(i)} <GameCard gameId={i}/> {/if}
      {/each}
    </section>
    <section id="adContainer">
      <ins 
        class="adsbygoogle"
        style="display:block; text-align:center;"
        data-ad-layout="in-article"
        data-ad-format="fluid"
        data-ad-client="ca-pub-4860967711062471"
        data-ad-slot="6823528647"
      ></ins>
    </section>
  {/if}
</div>

<style>
  #selectionAndAdContainer{
    display: grid;
    grid-template-columns: auto 200px;
    align-items: start;
    height: calc(100vh - 150px);

    #gameSelection{
      display: flex;
      flex-flow: row wrap;
      justify-content: flex-start;
    }

    aside, #adContainer{
      background-color: #333;
      border: black 2px solid;
      box-sizing: border-box;
      overflow-x: auto;
      margin: 20px;
    }

    aside{
      width: 160px;
      max-width: 160px;
      align-self: stretch;
    }

    #adContainer{
      min-height: 100px;
    }
  }

  @media (max-width: 767px) {
    #selectionAndAdContainer{ 
      grid-template-columns: 100%;
    }
  }
</style>
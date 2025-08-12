<script>
    import Paises from "./lib/países.svelte";
    const lista=["colombia","venezuela","ecuador","peru","brasil"]
</script>
<div class="main">
    {#each lista as pais}
        <div>
        <Paises {pais}></Paises>  
        </div>
    {:else}
        No existen elementos
    {/each}
</div>
<svelte:head>
    <title> paises de suramerica</title>
</svelte:head>
<style>
    .main{
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        grid-gap: 10px;
        grid-auto-rows: minmax(100px, auto);
    }
</style>
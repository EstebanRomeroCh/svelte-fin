<script>
    //importamos el componente parImpar.svelte y lo llamamos parImpar
    import ParImpar from "./lib/parImpar.svelte";
    let valor=0;
        // escuchamos el evento `input`
        const listenImput = (event) => valor = event.target.value
</script>

<main>
<!-- llamamos el componente que iniciamente procesa el valor de 0 -->
    <ParImpar numero={valor}/>
<!-- en el elemento input se coloca en values la variable valor que vale 0 -->
<!-- tambien se llama el evento on:input para que reaccione al ingresar los numeros -->
    <input value={valor} on:input={listenImput}>
</main>
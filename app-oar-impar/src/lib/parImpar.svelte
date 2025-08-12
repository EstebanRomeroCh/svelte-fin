<script>
    export  let numero; // exportamos la libreria para poder llamar en app.svelte
    let resultado;      // variable local
    $: if (numero ===0)    // se coloca el simbolo $: para generar reactividad em el if para resultado
        resultado="neutro";
    else
        if (numero%2===0)
            resultado="par";
        else
            resultado="impar";
</script>
<!-- Las bariables las llamamos entre llaves -->
<p>El número {numero} es {resultado} </p>
<style>
    p{
        color: rgb(34, 5, 112);
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        font-size: 25px;
    }
</style>
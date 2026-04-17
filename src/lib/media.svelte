<script>
// @ts-nocheck
  export let isDesktop;

  import { supabase } from '$lib/supabase.js';
  import { onMount } from 'svelte';


  let listaMidias = [];
  let carregando = true;
  let imagemSelecionadaUrl = null;
  let galeriaElement;
  let clickAgain = true;
  onMount(async () => {

    const { data, error } = await supabase.storage.from('general-media').list();

    if (error) {
      console.error("Erro ao buscar mídias:", error);
      return;
    }

    if (data) {
      
      const linksPromessas = data
        .filter(arquivo => arquivo.name !== '.emptyFolderPlaceholder' && !arquivo.name.endsWith('.mp3') && !arquivo.name.endsWith('.wav'))
        .map(async (arquivo) => {
          const { data: linkData } = supabase.storage.from('general-media').getPublicUrl(arquivo.name);
          return {
            nome: arquivo.name,
            url: linkData.publicUrl
          };
        });
        listaMidias = await Promise.all(linksPromessas);
    }
    carregando = false;

    isDesktop ? window.scrollTo({ top: 0, behavior: 'smooth' }) : window.scrollTo({ top: 800, behavior: 'smooth' });
  
  });

  function rolar(distancia){

    if (galeriaElement && clickAgain) {
      galeriaElement.scrollBy({ left: distancia, behavior: 'smooth' });
    }

    //Impede de apertar o botão
    clickAgain = false;

    //Libera o botão após 0.3 segundos
    setTimeout(() => {
      clickAgain = true;
    },300);
    
    /*
      Por que?
      Quando a função é chamada, ela realiza uma animação 'smooth', que incrementa os pixels de pouco em pouco até chegar na posição desejada.
      Ao chamar a função antes da animação terminar da maneira planejada, esta termina abruptamente e inicia outra da posição onde a última parou
      e pode fazer com que apareça menos ou mais conteúdo na tela.
      
      Resumindo:
      Se clicar muito rápido os quadrados saem do lugar.
      
    */
  }

  function abrirVisualizador(url) {
    imagemSelecionadaUrl = url;
    if (typeof document !== 'undefined') {
      document.body.style.overflow = 'hidden'; 
    }
  }

  function fecharVisualizador() {
    imagemSelecionadaUrl = null;
    if (typeof document !== 'undefined') {
      document.body.style.overflow = '';
    }
  }
  
</script>

<div class="conteudo-midia">
  <h2>Mídias</h2>
  <hr>  
  {#if carregando}

    <p>Carregando galeria do Supabase...</p>

  {:else if listaMidias.length === 0}

    <p>O bucket está vazio!</p>

  {:else}
  <div class="carrossel-wrapper">
  
    <button class="btn-rolagem esquerda" on:click={() => rolar(-360)} aria-label="Rolar para esquerda">&#10094; </button>
    <div class="galeria-grid" bind:this={galeriaElement}>

      {#each listaMidias as midia}

        <button class="quadrado-midia" on:click={() => abrirVisualizador(midia.url)}>

          <div class="imagem-bg" style="background-image: url('{midia.url}');"></div>
          
          <div class="legenda">{midia.nome}</div>

        </button>
      
      {/each}
      
    </div>
    <button class="btn-rolagem direita" on:click={() => rolar(360)} aria-label="Rolar para direita">&#10095;</button>
  </div>  
  {/if} 
  
</div>

{#if imagemSelecionadaUrl}
  <button class="overlay-visualizador" on:click={fecharVisualizador}>
    text
    <img src={imagemSelecionadaUrl} alt="Visualização ampliada" class="imagem-ampliada"/>
    
  </button>
{/if}

<style>
 .conteudo-midia {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    padding: 20px;
    box-sizing: border-box;
    overflow:hidden;
    display: block;
  }

  .conteudo-midia h2 {
    margin-top: 0;
    margin-bottom: 20px;
  }

  .carrossel-wrapper {
    display: flex;
    align-items: center; 
    width: 100%;
    gap: 15px; 
    position: relative;
  }

  .galeria-grid {
    display: flex;
    flex-wrap: nowrap; 
    gap: 20px;
    margin-top: 15px;
    width: 100%; 
    overflow-x: auto; 
    padding-bottom: 15px; 
  }

  .quadrado-midia {
    width: 160px;
    height: 160px;
    background: none;
    cursor: pointer;
    flex-shrink: 0; 
    padding: 0;
    position: relative;
    border: 1px solid #fff;
    border-radius: 10px;
    overflow: hidden;
    background-color: #111;
  }

  .imagem-bg {
    width: 100%;
    height: 100%;
    background-size: cover;
    background-position: center;
    transition: transform 0.3s;
  }

  .quadrado-midia:hover .imagem-bg {
    transform: scale(1.05); 
  }

  .legenda {
    position: absolute;
    bottom: 0;
    width: 100%;
    background: rgba(0, 0, 0, 0.7);
    color: #fff;
    font-size: 12px;
    padding: 8px;
    box-sizing: border-box;
    text-align: center;
    opacity: 0;
    transition: opacity 0.3s;
  }

  .quadrado-midia:hover .legenda {
    opacity: 1;
  }

  .overlay-visualizador {
    position: fixed; 
    top: 0;
    left: 0;
    width: 100vw;
    height: 100vh;
    background-color: rgba(0, 0, 0, 0.8);
    
    backdrop-filter: blur(8px); 
    -webkit-backdrop-filter: blur(8px); 
    
    display: flex;
    justify-content: center; 
    align-items: center; 
    z-index: 9999; 
    cursor: zoom-out;
    padding: 20px;
    box-sizing: border-box;
    border: none;
  }

  .imagem-ampliada {
    max-width: 90%; 
    max-height: 90vh; 
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5); 
    border-radius: 4px;
    cursor: default; 
    
    animation: zoomSuave 0.25s ease-out;
  }

  .btn-rolagem {
    background-color: rgba(255, 255, 255, 0.1);
    color: white;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 50%;
    width: 45px;
    height: 45px;
    font-size: 20px;
    cursor: pointer;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: all 0.2s;
    flex-shrink: 0; 
    z-index: 5;
  }

@media (max-width: 768px) {

  .conteudo-midia {
    width: 100%;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    align-items: flex-start;
    padding: 20px;
    box-sizing: border-box;
    overflow:hidden;
    display: block;
    position: relative; 
    z-index: 10;
    margin-top: 20px; 
    padding: 10px;
  }

  .carrossel-wrapper {
      display: block; 
    }

  .galeria-grid {
    -webkit-overflow-scrolling: touch;
    padding-bottom: 10px;
  }

  .quadrado-midia {
    width: 130px; 
    height: 130px;
  }

  .imagem-ampliada {
    max-width: 95%;
  }

  .btn-rolagem {
      display: none;
    }

}

@keyframes zoomSuave {
  from { transform: scale(0.9); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
} 
</style>
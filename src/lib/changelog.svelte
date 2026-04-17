<script>
  // ISSO NÃO É A VERSÃO FINAL
  const atualizacoes = [
    {
      versao: "1.3.0",
      data: "16/04/2026",
      tipo: "Feature",
      descricao: "Implementado visualizador de imagens (Lightbox) e sistema de changelog dinâmico."
    },
    {
      versao: "1.0",
      data: "15/04/2026",
      tipo: "Fix",
      descricao: [
        "Arrumado erros onde as abas 'Mídia' e 'Contatos' apareciam com dimensões menores para dispositivos mobile.",
        "Interface para usuários mobile foi alterada para melhor vizualização em dispositivos móveis"
        ]
    },
    {
      versao: "1.1.0",
      data: "14/04/2026",
      tipo: "Fix",
      descricao: "Suporte para dispositivos móveis"
    },
    {
      versao: "1.0.0",
      data: "09/04/2026",
      tipo: "Lançamento",
      descricao: "Primeira versão do portfólio online no Nekoweb com integração Supabase."
    }
  ];
</script>

<div class="changelog-container">
  <h3> Changelog</h3>
  <hr/>

  <div class="lista-updates">
    {#each atualizacoes as update}
      <div class="item-update">
        <div class="header-update">
          <span class="versao">v{update.versao}</span>
          <span class="data">{update.data}</span>
          <span class="tag {update.tipo.toLowerCase()}">{update.tipo}</span>
        </div>
        <p class="descricao">{update.descricao}</p>
      </div>
    {/each}
  </div>
</div>

<style>
  .changelog-container {
    padding: 20px;
    color: white;
    font-family: 'Courier New', Courier, monospace;
  }

  h3 { margin-bottom: 10px; color: #b388ff; }

  .lista-updates {
    display: flex;
    flex-direction: column;
    gap: 20px;
    margin-top: 20px;
  }

  .item-update {
    border-left: 2px solid #333;
    padding-left: 15px;
    transition: border-color 0.3s;
  }

  .item-update:hover { border-color: #b388ff; }

  .header-update {
    display: flex;
    gap: 10px;
    align-items: center;
    font-size: 0.9em;
    margin-bottom: 5px;
  }

  .versao { font-weight: bold; color: #fff; }
  .data { color: #888; }

  .tag {
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 0.7em;
    text-transform: uppercase;
  }

  .tag.feature { background: #2e7d32; }
  .tag.fix { background: #c62828; }
  .tag.lançamento { background: #1565c0; }

  .descricao { font-size: 0.9em; line-height: 1.4; color: #ccc; }
</style>
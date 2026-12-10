<!DOCTYPE html>
<html lang="pt-BR">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Localizador SUS & Farmácia Popular</title>
        <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
        <link rel="stylesheet" href="css/estilo.css">
    </head>
    <body>
        <div class="dashboard-container">
            <header>
                <h1>Localizador de Saúde e Medicamentos</h1>
                <p>Sincronizado com MockAPI Cloud (Base OpenDataSUS)</p>
            </header>

            <section class="busca-box">
                <form id="form-busca">
                    <input type="text" id="input-cep" placeholder="Digite o CEP (ex: 70040010)" maxlength="8">
                    <select id="filtro-tipo">
                        <option value="todos">Todos os estabelecimentos</option>
                        <option value="ubs">Atendimento Especializado / UBS</option>
                        <option value="farmacia">Farmácia Popular</option>
                        <option value="upa">UPA 24h (Urgência)</option>
                        <option value="hospital">Hospital</option>
                        <option value="caps">CAPS (Saúde Mental)</option>
                    </select>
                    <button type="submit">Filtrar</button>
                    <button type="button" id="btn-limpar">Mostrar Todos</button>
                </form>
                <div id="status-api"></div>
            </section>

            <div class="row-conteudo">
                <div id="lista-unidades" class="box-painel lista"></div>
                <div id="mapa" class="box-painel"></div>
            </div>
        </div>

        <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
        <script src="js/script.js"></script>
    </body>
</html>

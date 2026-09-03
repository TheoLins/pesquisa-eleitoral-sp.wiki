Bem vindo para a Pesquisa de intenção de votos para o estado de São Paulo!
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistema de Votação com Foco Automático</title>
    <style>
        :root {
            --bg-topo: #1c5f6e;
            --texto-amarelo: #f3b134;
            --onda-verde: #76b843;
            --cinza-borda: #4a4a4a;
            --btn-confirma: #2ecc71;
            --btn-corrige: #e74c3c;
            --btn-branco: #ffffff;
        }

        body {
            font-family: 'Arial', sans-serif;
            background-color: #eef2f3;
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 30px;
        }

        .layout-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 40px;
            max-width: 1100px;
            width: 100%;
        }

        .cola-card {
            background-color: white;
            width: 420px;
            border: 2px solid #ddd;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            overflow: hidden;
            border-radius: 8px;
        }

        .cola-header {
            background-color: var(--bg-topo);
            color: white;
            text-align: center;
            padding: 20px 10px;
        }

        .cola-header h1 {
            color: var(--texto-amarelo);
            font-size: 20px;
            margin: 0 0 5px 0;
            text-transform: uppercase;
        }

        .cola-header p {
            font-size: 12px;
            margin: 0;
            opacity: 0.9;
        }

        .wave-separator {
            background-color: var(--onda-verde);
            height: 12px;
            width: 100%;
            background-image: radial-gradient(circle at 50% 100%, transparent 6px, var(--onda-verde) 7px);
            background-size: 16px 12px;
        }

        .cola-body {
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .cargo-section {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: #fafafa;
            padding: 10px;
            border-radius: 6px;
            border: 1px dashed #ccc;
        }

        .cargo-title {
            font-size: 12px;
            font-weight: bold;
            color: var(--cinza-borda);
            text-transform: uppercase;
            margin-bottom: 8px;
        }

        .inputs-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            width: 100%;
            max-width: 320px;
        }

        .boxes-group {
            display: flex;
            gap: 4px;
        }

        .digit-box {
            width: 32px;
            height: 38px;
            border: 2px solid var(--cinza-borda);
            text-align: center;
            font-size: 22px;
            font-weight: bold;
            color: #333;
        }

        .candidato-preview {
            width: 70px;
            height: 60px;
            border: 1px solid #ccc;
            background-color: #eee;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 10px;
            color: #555;
            background-size: cover;
            background-position: center;
            border-radius: 4px;
            text-align: center;
            font-weight: bold;
            padding: 2px;
            box-sizing: border-box;
        }

        .urna-botoes {
            display: flex;
            justify-content: space-between;
            padding: 0 20px 20px 20px;
            gap: 10px;
        }

        .btn-urna {
            flex: 1;
            padding: 12px;
            font-size: 14px;
            font-weight: bold;
            border: 1px solid #999;
            border-radius: 4px;
            cursor: pointer;
            text-transform: uppercase;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .btn-confirma { background-color: var(--btn-confirma); color: white; border-color: #27ae60; }
        .btn-corrige { background-color: var(--btn-corrige); color: white; border-color: #c0392b; }
        .btn-branco { background-color: var(--btn-branco); color: #333; }

        .public-dashboard {
            background: white;
            flex: 1;
            min-width: 450px;
            padding: 25px;
            border-radius: 8px;
            border: 1px solid #ddd;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .public-dashboard h2 {
            margin-top: 0;
            color: var(--bg-topo);
            border-bottom: 3px solid var(--texto-amarelo);
            padding-bottom: 8px;
            text-align: center;
        }

        .categoria-resultado {
            margin-bottom: 25px;
            background: #fdfdfd;
            padding: 15px;
            border-radius: 6px;
            border-left: 5px solid var(--bg-topo);
            box-shadow: 0 1px 4px rgba(0,0,0,0.05);
        }

        .categoria-resultado h3 {
            margin: 0 0 10px 0;
            font-size: 14px;
            color: #333;
            text-transform: uppercase;
            border-bottom: 1px solid #eee;
            padding-bottom: 4px;
        }

        .barra-votos-container {
            background: #eee;
            height: 18px;
            border-radius: 9px;
            overflow: hidden;
            margin-top: 4px;
            margin-bottom: 12px;
        }

        .barra-votos-preenchimento {
            background: linear-gradient(90deg, var(--bg-topo), var(--onda-verde));
            height: 100%;
            width: 0%;
            transition: width 0.4s ease-out;
        }

        .info-candidato {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
        }
    </style>
</head>
<body>

<div class="layout-container">
    
    <div class="cola-card">
        <div class="cola-header">
            <h1>No Dia 04/10, Leve a Cola!</h1>
            <p>Digite os números e clique em CONFIRMA para votar anonimamente</p>
        </div>
        <div class="wave-separator"></div>
        
        <div class="cola-body">
            <!-- Deputado Federal -->
            <div class="cargo-section" data-cargo="fed">
                <div class="cargo-title">Deputada ou Deputado Federal</div>
                <div class="inputs-container">
                    <div class="boxes-group">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                    </div>
                    <div class="candidato-preview" id="pic-fed">Sem Foto</div>
                </div>
            </div>

            <!-- Deputado Estadual -->
            <div class="cargo-section" data-cargo="est">
                <div class="cargo-title">Deputada ou Deputado Estadual</div>
                <div class="inputs-container">
                    <div class="boxes-group">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                    </div>
                    <div class="candidato-preview" id="pic-est">Sem Foto</div>
                </div>
            </div>

            <!-- Senador 1 -->
            <div class="cargo-section" data-cargo="sen1">
                <div class="cargo-title">Senadora ou Senador (1ª vaga)</div>
                <div class="inputs-container">
                    <div class="boxes-group">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                    </div>
                    <div class="candidato-preview" id="pic-sen1">Sem Foto</div>
                </div>
            </div>

            <!-- Senador 2 -->
            <div class="cargo-section" data-cargo="sen2">
                <div class="cargo-title">Senadora ou Senador (2ª vaga)</div>
                <div class="inputs-container">
                    <div class="boxes-group">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                    </div>
                    <div class="candidato-preview" id="pic-sen2">Sem Foto</div>
                </div>
            </div>

            <!-- Governador -->
            <div class="cargo-section" data-cargo="gov">
                <div class="cargo-title">Governadora ou Governador</div>
                <div class="inputs-container">
                    <div class="boxes-group">
                        <input type="text" class="digit-box" maxlength="1">
                        <input type="text" class="digit-box" maxlength="1">
                    </div>
                    <div class="candidato-preview" id="pic-gov">Sem Foto</div>
                </div>
            </div>

            <!-- Presidente -->
            <div class="cargo-section" data-cargo="pres">
                <div class="cargo-title">Presidente da República</div>
                <div class="inputs-container">
                    <div class="boxes-group">
</body?
</html>
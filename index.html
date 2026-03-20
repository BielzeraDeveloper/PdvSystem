<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Sistema de Vendas</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <style>
        body { font-family: sans-serif; padding: 20px; background: #f0f0f0; }
        #cupom-preview { 
            background: white; 
            font-family: monospace; 
            white-space: pre; 
            padding: 20px; 
            border: 1px solid #ccc;
            display: inline-block;
        }
    </style>
</head>
<body>
    <h2>Nova Venda</h2>
    <input type="text" id="cliente" placeholder="Nome do Cliente"><br><br>
    <div id="produtos">
        <input type="text" class="item" placeholder="Produto">
        <input type="number" class="qtd" placeholder="Qtd">
        <input type="number" class="preco" placeholder="Preço">
    </div>
    <br>
    <button onclick="gerarCupom()">Gerar PDF</button>
    <hr>
    <div id="cupom-preview">Previa do cupom aparecerá aqui...</div>

    <script>
        function gerarCupom() {
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF({
                unit: 'mm',
                format: [80, 150] // Tamanho de papel térmico
            });

            const cliente = document.getElementById('cliente').value;
            const item = document.querySelector('.item').value;
            const qtd = document.querySelector('.qtd').value;
            const preco = document.querySelector('.preco').value;
            const total = (qtd * preco).toFixed(2);

            // Montando o texto igual ao Python
            let layout = `
================================
       VENDAS AUXILIAR
--------------------------------
CLIENTE: ${cliente}
--------------------------------
ITEM       QTD         TOTAL
${item.padEnd(10)} ${qtd.toString().padStart(3)} ${total.padStart(12)}
--------------------------------
TOTAL R$ ${total.padStart(16)}
================================
   OBRIGADO PELA PREFERENCIA!
================================`;

            // Mostra na tela
            document.getElementById('cupom-preview').innerText = layout;

            // Gera o PDF
            doc.setFont("courier");
            doc.setFontSize(10);
            doc.text(layout, 5, 10);
            doc.save(`venda_${cliente}.pdf`);
        }
    </script>
</body>
</html>

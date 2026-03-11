# notas-atletas
let atletas = [
 {
   nome: " Marina Silva",
   notas: [4, 5.78, 8, 6, 7.88]
 },
 {
   nome: "Fernando Henrique",
   notas: [8, 9, 7, 7, 8.33]
 },
 {
   nome: "Luis Inacio",
   notas: [4, 3, 6.2, 5, 7]
 },
 {
   nome: "Nicolas Ferreira",
   notas: [10, 10, 10, 10, 10]
 }
];
function processarAtletas(listaAtletas) {
    for (let i = 0; i < listaAtletas.length; i++) {
        let atleta = listaAtletas[i];
        
        // Cria uma cópia das notas para não alterar a matriz original ao ordenar
        let notasOrdenadas = [...atleta.notas].sort((a, b) => a - b);
        
        // Elimina a maior e a menor nota usando slice
        let notasComputadas = notasOrdenadas.slice(1, 4);
        
        // Calcula a soma das notas computadas usando forEach
        let soma = 0;
        notasComputadas.forEach(function(nota) {
            soma = soma + nota;
        });
        
        // Calcula a média baseada no tamanho da matriz de notas computadas
        let media = soma / notasComputadas.length;
        
        // Exibe o resultado conforme as especificações
        console.log(`Atleta: ${atleta.nome.trim()}`);
        console.log(`Notas Obtidas: ${atleta.notas.join(", ")}`);
        console.log(`Média Válida: ${media}`);
        console.log(""); // Linha em branco para separar os atletas
    }
}

// Executa a função
processarAtletas(atletas);
 


Descrição do problema: Trata-se de um utilitário baseado na técnica de esteganografia digital, onde o usuario digita uma ou mais palavras que ele queira tornar oculto
   dentro de uma imagem também escolhida por ele. O utilitário possui as duas funcionalidades, gravar a mensagem oculta em uma imagem e ler uma mensagem a partir de uma imagem
   
   Requisitos: A imagem deve estar no formato BMP 24bits
   
   Breve descrição das Variáveis usadas:
        nomearquivo   - conterá o nome do arquivo escolhido pelo usuário
        response      - aponta para o elemento textarea na página html com Id("response") - área usada para exibir a mensagem codificada para binário
        txtsecreta    - aponta para o elemento textarea na página html com Id("txtsecreta") - área usada para exibir a mensagem resgatada a partir da imagem
        leitura       - aponta para o elemento textarea na página html com Id("arquivo") - é o elemento usado para a escolha do arquivo original, ou seja, antes da inserção da msg oculta
        leitura2      - aponta para o elemento textarea na página html com Id("arquivo2") - é o elemento usado para a escolha do arquivo destino, ou seja, conterá a msg oculta
        dados/dados2  - variáveis auxiliares que receberão o conteúdo dos arquivos BMP já convertidos em Uint8Array
        offset        - é o offset inicial valor 64 em decimal, associado aos dados das cores de cada pixel em um arquivo BMP
        novobmp       - variável auxiliar armazena o conteúdo de uma imagem BMP no formato Int8Array (inteiros 8 bits)
        tamanho     - conterá o tamanho da mensagem em bytes (este dado é armazenado no offset 53 do arquivo bmp
        msgsecreta/saidabits  - variáveis auxiliares para guardar o texto a ser copiado para a textarea
    
    Breve funcionamento do algoritmo:
        A ideia é ler uma mensagem de texto digitada pelo usuário, transformar cada caractere ASCII desta mensagem em seu equivalente binário, extrair cada bit obtido neste passo,
        e inserir 1 bit para cada byte de cor, no caso, "zero" o bit menos significativo de cada byte, e substitui pelos bits obtidos a partir da mensagem.
        Ao final, eu gravo os dados finais em um novo arquivo chamado blob.bmp, este arquivo é uma cópia do BMP original, mas com a msg oculta inserida por este processo
        Como o formato BMP 24bits possui 8 bits de profundidade para cada elemento de cor R (red), G (green) e B (blue), a perda/adulteração do bit menos significativo de cada byte 
        é imperceptível aos olhos humanos, além disso, o tamanho original e final não é alterado usando este processo

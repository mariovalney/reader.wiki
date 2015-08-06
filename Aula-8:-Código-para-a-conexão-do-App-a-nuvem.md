````
// As variáveis da conexão devem ser declaradas fora do try/catch
HttpURLConnection urlConnection = null;
BufferedReader reader = null;
 
// Irá conter a resposta como uma string
String responseJson = null;
 
try {
    // Constrói a URL a que iremos enviar o Request
    // Mais detalhes em: http://api.jangal.com.br/reader
    URL url = new URL("http://api.jangal.com.br/reader/v1/categorias");
 
    // Cria o Request (GET) e abre a conexão
    urlConnection = (HttpURLConnection) url.openConnection();
    urlConnection.setRequestMethod("GET");
    urlConnection.connect();
 
    // Lê a o input stream (entrada) como uma string
    InputStream inputStream = urlConnection.getInputStream();
    StringBuffer buffer = new StringBuffer();
    if (inputStream == null) {
        // Se for nulo, mantemos a resposta como "null"
        responseJson = null;
    }
    reader = new BufferedReader(new InputStreamReader(inputStream));
  
    String line;
    while ((line = reader.readLine()) != null) {
        buffer.append(line);
    }

    if (buffer.length() == 0) {
        // Como o buffer está vazio, a resposta também estará
        responseJson = null;
    }

    // Atribui o buffer como string à variável que armazena a resposta
    responseJson = buffer.toString();
} catch (IOException e) {
    Log.e(LOG_TAG, "Erro: ", e);
    // Como houve uma excessão, deixamos a resposta como null
    responseJson = null;
} finally{
    if (urlConnection != null) {
        // Se houve conexão, fechamos
        urlConnection.disconnect();
    }
    if (reader != null) {
        // Se o reader não estiver nulo ainda, tentamos fechar
        try {
            reader.close();
        } catch (final IOException e) {
            // Se houver excessão ao fechar, escrevemos um Log
            Log.e(LOG_TAG, "Erro fechando o (BufferedReader) reader", e);
        }
    }
}
````
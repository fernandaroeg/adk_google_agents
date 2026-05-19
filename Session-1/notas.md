# Sesion 1: LLM concepts
LLM is a deep learning algorithm with approx. 100 million params
- aprox 150 modelos en todo el mundo, casi todos chinos
- unico de latam, es chileno, latamGPT: https://www.latamgpt.org/en
- buscar universidad de chile en Huggingface
- ENTITY RECOGNITION!! modelos que detectan nombres, correos, direcciones nombrados, buscar BERT en huggingFace en googlebert
- A todos los LLM actuales les cuesta la desambiguacion: banco es la entidad que guarda dinero, o tambien la cosa donde te sientas, o banco de peces.
- Tareas LLM: resumenes, clasificacionn, sentiment analysis, traduccion, generacion de texto
- spaCy libreria para procesar lenguaje natural en python (sin LLM) https://spacy.io/
- usar modelos pequeños puede ayudar a reducir costos, entrenamiento acotado, puede mejorar latencia para procesar menos paràmetros
- music generation with transformer architectures repo Juan interesante, https://github.com/jggomez/music-generation-transformers
- google Gemma es opensource, corre en una rbpi, https://deepmind.google/models/gemma/gemma-4/
- SLM small language models
- Niveles para interactuar con el LLM a traves de APIS:
    - 1. api call simple, llamas el api de gemini
    - 2. sdk, llamas el sdk de gemini 
    - 3. framework, llamas a langChain o langGraph que encapsulan los sdk de distintos proveedores
... insertar aqui rubricas
- LLM arenas donde se evaluan benchmarks de modelos
- Evaluacion de modelos en vertex AI: https://docs.cloud.google.com/vertex-ai/docs/evaluation/introduction?hl=es
- VIDEO en su canal del model Garden, elegis un modelo, lo monta y te hace un endpoint para acceder a el, y te cobran el hardware 
- client = genai.Client(api_key=YOUR_API_KEY) las regiones de gemini y openAI tienen limitantes de tokens/minuto y requests/minuto, ej. si solo se aceptan 500 request por minuto y tienes 600 usuarios a 100 les va a salir error 404, pero no entendì como el client elige la region...
- mlflow.org, te ayuda a generar un gateway para distribuir usuarios por regiones si se satura una region, gateway distribuyen cargas (sistema real en produccion)
- light API 
- embeddings, es para generar vectores numericos a partir de los tokens
- los llms api cobran por tokens de entrada y tokens de salida
- TODO: generar un cookbook de como reducir gastos en tokens/api calls (ej. usar el menor contexto posible, usar modelos mas pequeños, usar modelos optimizados para tareas especificas, etc) 
- para reducir costos tambien configurar thinking del modelo a minimal
- top_p:  (top probability)
    - mi perro bonito esta..., softmax()
    - {jugando(0.4), saltando(0.25), comiendo(0.2), durmiendo(0.15), ...} 
    - si siempre elegimos el mayor el modelo va a ser muy deterministico, el perro siempre va a estar jugando (si es lo que mas alta probabilidad tiene)
    - con top_p topas la probabilidad acumulada para eligir la siguiente palabra. Ej top_p = 0.75 va a tomar los que tengan de 75% de probabliddas para arriba
- pero un LLM nunca va a ser 100% deterministico porque las matematicas de la neurona no son exactas, pero pue
- el max_output_tokens por default tiene como 4000, es imporante bajarlo como hasta 1024 para reducir costos
- client.chats.create(...,), con chats guarda memorio y si le pides history te devuelve un diccionario de mensajes, y ya tu lo guardas en una base de datos para cuando regrese el usuario
- region por default siempre el us-central
- TAREA: averiguar que hace el top_k  

# Sesion 2 Tools y RAG
- error 429 recursos agotados puede que sea que esta saturado el servidor no que te quedaste sin tokens, le puedes poner condiciones al còdigo para que lo intente varias veces, retry
![alt text](<Screenshot 2026-05-13 at 7.14.55 p.m..png>)
- Los LLMs solo ven el docstring y el type hint, no ven el resto del codigo, por eso es importante que el docstring sea claro y completo.
- With LLM's its hard to go from prototype to a reliable production system (hallucinations, lack of determinism)
- Se pueden reducir las alucinaciones de los LLMs usando RAG, incrementando contexto, usando herramientas o haciendo fine tunning.
- RAG: datos propios que se le pasan al LLM, se lo puedes pasar todo o pasarselo en pedazos vectorizando el texto y despues lo equivalente a hacer un query en la base de datos seria buscando por distancia del coseno entre el vector de query y los vectores en la base de datos, y se lo pasas como contexto al LLM.
- 2 pasos: 
    1. preparar datos: convertirlos a embeddings, guardarlos en una base de datos vectorial. En la base de datos se guarda el vector y el metadata (texto original). Se pueden dividir los documentos en trozos para mejorar la precision (Chunking). Se pueden usar librerias como LangChain, llama-index, etc. para hacer este proceso mas facil. 
    2. retrieve data: hacer query en la base de datos para obtener los vectores mas cercanos al query, y pasarselos como contexto al LLM
- Mongo, Firestore, entre soportan bases de datos vectoriales
- Tecnica para mejorar resultados en busquedas de bases de datos vectoriales muy grandes: a los embeddings los guardamos en la DB con metadata y creamos un tool que primero filtra en base a la metadata y luego los entries filtrados se los pasamos a la busqueda de embeddings por distancia de coseno
- Tambien hay re-rag, y agentic rag, o la tecnica de preguntar 3 cosas para delimitar màs la bùsqueda
- Existen modelos open source de embeddings, google tiene uno, aunque no son caros dice Juan que una vez hizo embedings como de 2M de datos y pago 20dlrs
- Un agentic rag, optimiza el query para buscar en la base de datos
- con la libreria de google es rapido, sencillo de implementar, modelo de embaddings state of the art, usa agentic rag, desventaja te tienes que acoplar a google sus herramientas, pagarles lo que te digan y a fuerza gemini, en el gemini api buscar file search gemini, y otra desventaja es que los datos no los puedes exportar
- Multihop, buscas info. que esta distribuida en varias hojas (en varios chunks) tema en pagina 20, relacionado a mencion en pagina 100, entonces el RAG empieza a fallar xq la relacion esta en varios chunks... para solucionar este problema se usa un grafo-GraphRAG 
- GraphRAG Neo 4j and Gemini notebook:  
    - Neo4j es la mejor libreria de graphrag, y tiene el SiempleKGpipeline funct que genera el grafo
- Reasoning and Act, react te obliga a que el LLM piense, actue, y luego vuelva a pensar, de manera iterativa

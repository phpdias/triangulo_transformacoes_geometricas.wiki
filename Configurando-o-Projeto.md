# OpenGL

<p>

Compatível com `Windows` e `Linux`

- **Não** é suportado pelo o **MAC**

- O **CPU e GPU** tem que ter **compatibilidade** com o **OpenGL**

- É **possível verificar** através do aplicativo [GPU-Z](https://www.techpowerup.com/download/techpowerup-gpu-z)

- Normalmente vem instalado com o sistema operacional windows
- É necessário ter o driver de vídeo instalado

- [Como baixar o OpenGL](https://www.khronos.org/opengl/wiki/Getting_Started#Downloading_OpenGL)

![image](https://user-images.githubusercontent.com/84406892/196053937-b8417d84-3206-42c3-b28a-0a40c6e8a4ca.png)

[Documentação do OpenGL](https://registry.khronos.org/OpenGL-Refpages/gl4/)

</p>

# Preparando o ambiente de desenvolvimento

<p>

- [Visual Studio 2022](https://visualstudio.microsoft.com/pt-br/vs/community/)

- Pacotes
  - Desenvolvimento desktop com C++
    - Neste grupo selecione também a Ferramentas de build do MSVC v143 - VS; 
  - Desenvolvimento desktop com .NET
  - Desenvolvimento de Jogos com a Unity
  - Desenvolvimento de jogos com C++

- Extensões
  - [Output enhancer](https://marketplace.visualstudio.com/items?itemName=NikolayBalakin.Outputenhancer)
    - Colore as informações do consol

</p>

# CMake

<p>

## Configurando o CMake no Visual Studio Code.
- Tentando o ambiente
- Abra o “Prompt de Comando do Desenvolvedor para VS 2022”. Fica no meu iniciar na pasta do Visual Studio 2022.
  - Digite: `cmake --version`

![image](https://user-images.githubusercontent.com/84406892/196698215-544823b9-e7aa-4a7b-bf23-b94acc29984f.png)



# Configuração básica de um projeto com OpenGL

## Criando um projeto
1. Crie uma pasta (exemplo: compgrafica) no diretório que preferir.
2. Abra a pasta e clique com o botão direito e escolha abrir com o Visual Studio.
3. Insira os arquivos `main.cpp` e `CMakeList.txt` disponíveis no repositório.

- Toda vez que salvar o arquivo o projeto será reconfigurado e o executável será 
compilado.

- Agora o Visual Studio consegue executar o projeto, basta selecionar ele no 
botão de executar

![image](https://user-images.githubusercontent.com/84406892/197079341-e169de15-03e0-454f-b88f-d2c84486d7e7.png)

Através do atalho `CTRL + F5`, também `compila` e `executa` **o projeto**.

![image](https://user-images.githubusercontent.com/84406892/197079519-46299b2e-4def-4e56-bc3f-0bbfc4e974d7.png)

- Note que o diretório out/build foi criado, lá que é construído o executável.

![image](https://user-images.githubusercontent.com/84406892/197079602-319b1137-f7cb-4c02-9e8d-565db2b8e2bb.png)


## Dependências

- [GLM – OpenGL Mathematics](https://glm.g-truc.net/0.9.9/index.html)

- [GLFW - OpenGL Framework](https://www.glfw.org/)

- [GLEW - OpenGL Extension Wrangler](http://glew.sourceforge.net/)

- [STB – Single File Libary](https://github.com/nothings/stb)

Basta realizar o download de todas as bibliotecas listadas acima.

Cada site tem sua particularidade, basta identificar a seção de download dos binários (DLL e executáveis).

### Configurando as Dependências

Crie uma pasta “dependências” e extraia as bibliotecas baixadas.

Pode renomear as pastas para facilitar identificação. Exemplo:
 
• glew 

• glfw 

• Glm

• stb

![image](https://user-images.githubusercontent.com/84406892/197080409-5e62d777-14ba-459f-8548-20792ded68b7.png)

`Atenção`

Dentro da pasta dependências/glm /glm/glm

Pegue todo o **conteúdo** da `última pasta glm` e **coloque** na pasta `glm anterior`

</p>
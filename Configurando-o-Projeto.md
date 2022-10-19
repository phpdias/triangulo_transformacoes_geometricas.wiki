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

</p>

# Configuração básica de um projeto com OpenGL

## Criando um projeto
1. Crie uma pasta (exemplo: compgrafica) no diretório que preferir.
2. Abra a pasta e clique com o botão direito e escolha abrir com o Visual Studio.
3. Criar um arquivo com o nome `main.cpp`

### Conteúdo do `main.cpp`

<p>

```
#include <iostream>

int main(){
	std::cout << "Computação Gráfica com OpenGL" << std::endl;
	return 0;
}
```

O Visual Studio não reconhece isso como um projeto C++, ou uma solution de desenvolvimento, portanto não será possível executar da forma que está.

É necessário configurar o CMAKE para construir o projeto e permitir a execução do mesmo.

</p>

### Dentro da pasta criada

<p>

- Criar um arquivo com nome `CMakeList.txt`
  - Só de criar o arquivo o Visual Studio vai identificar que é uma configuração do CMake

![image](https://user-images.githubusercontent.com/84406892/196702260-788a90d5-cee9-476f-bd6c-532cc60a510d.png)



</p>
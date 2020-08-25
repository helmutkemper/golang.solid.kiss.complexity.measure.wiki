O objetivo desse texto não é ensinar docker. Nesse ponto, presumo que você já sabe o 
básico, por isto, este texto é sobre o ponto de vista do Golang.

Caso necessite de ajuda, [**esse link**](https://github.com/gomex/docker-for-developers)
pode ser um bom início.

### Projeto Moby

O [**projeto Moby**](https://github.com/moby/moby) foi minha porta de entrada no Docker
controlado por aplicações Golang e ele é bem completo. O lado ruim dele é a falta de
padrão para alguns pontos do código e a falta de documentação relevante para quem cai de
paraquedas.

Para facilitar a vida, aproveitei a pandemia para fazer 
[**este repositório**](https://github.com/helmutkemper/iotmaker.docker) com uma série de
funcionalidades padronizadas, testadas e prontas para usar. 

Ele virou um hobby e está sempre sendo atualizado, pois, falta melhorar a documentação e 
os testes.

Um projeto derivado dele e fácil de usar é o meu 
[**aquário de baleias**](https://github.com/helmutkemper/iotmaker.docker.util.whaleAquarium).

Ele permite subir algumas aplicações docker para quem quer comodidade. Por exemplo, o 
código abaixo levanta uma instância MongoDB, com dados efémeros, de forma automática para
testes.

```golang
package factoryContainerMongoDB

import (
	"context"
	"fmt"
	iotmakerDocker "github.com/helmutkemper/iotmaker.docker"
	"github.com/helmutkemper/iotmaker.docker.util.whaleAquarium/v1.0.0/toolsGarbageCollector"
	"github.com/helmutkemper/iotmaker.docker/factoryDocker"
	"go.mongodb.org/mongo-driver/mongo"
	"go.mongodb.org/mongo-driver/mongo/options"
	"go.mongodb.org/mongo-driver/mongo/readpref"
	"time"
)

func ExampleNewSingleEphemeralInstanceMongo() {
	var err error
	var pullStatusChannel = factoryDocker.NewImagePullStatusChannel()

	go func(c chan iotmakerDocker.ContainerPullStatusSendToChannel) {

		for {
			select {
			case status := <-c:
				fmt.Printf("image pull status: %+v\n", status)

				if status.Closed == true {
					fmt.Println("image pull complete!")
                    return
				}
			}
		}

	}(*pullStatusChannel)

	err, _ = NewSingleEphemeralInstanceMongo(
		"container_delete_before_test",
		KMongoDBVersionTag_latest,
		pullStatusChannel,
	)
	if err != nil {
		panic(err)
	}

	var mongoClient *mongo.Client
	var ctx context.Context
	mongoClient, err = mongo.NewClient(options.Client().ApplyURI("mongodb://127.0.0.1:27017"))
	if err != nil {
		panic(err)
	}

	ctx, _ = context.WithTimeout(context.Background(), 60*time.Second)
	err = mongoClient.Connect(ctx)
	if err != nil {
		panic(err)
	}

	ctx, _ = context.WithTimeout(context.Background(), 60*time.Second)
	err = mongoClient.Ping(ctx, readpref.Primary())
	if err != nil {
		panic(err)
	}

	fmt.Println("ping ok")

	err = toolsGarbageCollector.RemoveAllByNameContains("delete")
	if err != nil {
		panic(err)
	}
}
```

### Explicando o código acima passo a passo

Essa parte do código imprime na saída padrão tudo o que o docker retorna, e serve de 
debug.

```golang
	var pullStatusChannel = factoryDocker.NewImagePullStatusChannel()

	go func(c chan iotmakerDocker.ContainerPullStatusSendToChannel) {

		for {
			select {
			case status := <-c:
				fmt.Printf("image pull status: %+v\n", status)

				if status.Closed == true {
					fmt.Println("image pull complete!")
                    return
				}
			}
		}

	}(*pullStatusChannel)
```

Sobe o MongoBd e inicializa ele com a configuração padrão.

```golang
	err, _ = NewSingleEphemeralInstanceMongo(
		"container_delete_before_test",
		KMongoDBVersionTag_latest,
		pullStatusChannel,
	)
	if err != nil {
		panic(err)
	}
```

Seria o código da sua aplicação MongoDB de teste.

```golang
	var mongoClient *mongo.Client
	var ctx context.Context
	mongoClient, err = mongo.NewClient(options.Client().ApplyURI("mongodb://127.0.0.1:27017"))
	if err != nil {
		panic(err)
	}

	ctx, _ = context.WithTimeout(context.Background(), 60*time.Second)
	err = mongoClient.Connect(ctx)
	if err != nil {
		panic(err)
	}

	ctx, _ = context.WithTimeout(context.Background(), 60*time.Second)
	err = mongoClient.Ping(ctx, readpref.Primary())
	if err != nil {
		panic(err)
	}

	fmt.Println("ping ok")
```

Apaga tudo o que tiver a palavra 'delete', após os testes. Isso quer dizer, imagem, rede
e containers rodando.

```golang
	err = toolsGarbageCollector.RemoveAllByNameContains("delete")
	if err != nil {
		panic(err)
	}
```

### Usando o seu código Golang e o Docker

O código abaixo sobe uma imagem com um pequeno servidor web simples rodando na porta 
3000.

```golang
package factoryContainerFromRemoteServer

import (
	"fmt"
	"github.com/docker/docker/api/types/mount"
	"github.com/docker/go-connections/nat"
	iotmakerDocker "github.com/helmutkemper/iotmaker.docker"
	"github.com/helmutkemper/iotmaker.docker.util.whaleAquarium/v1.0.0/toolsGarbageCollector"
	"github.com/helmutkemper/iotmaker.docker/factoryDocker"
	"io/ioutil"
	"net/http"
)

// Before run this example, you must create a file [windows: C:]/static/index.html and put
// "It's alive!" inside file, without html tags and line breaks.
func ExampleNewContainerFromRemoteServerChangeExposedPortAndVolumes() {
	var err error
	var pullStatusChannel = factoryDocker.NewImagePullStatusChannel()
	var volumesList []mount.Mount

	go func(c chan iotmakerDocker.ContainerPullStatusSendToChannel) {

		for {
			select {
			case status := <-c:
				fmt.Printf("image pull status: %+v\n", status)

				if status.Closed == true {
					fmt.Println("image pull complete!")
                    return
				}
			}
		}

	}(*pullStatusChannel)

	currentPort, err := nat.NewPort("tcp", "3000")
	if err != nil {
		panic(err)
	}

	newPort, err := nat.NewPort("tcp", "8080")
	if err != nil {
		panic(err)
	}

	currentPortList := []nat.Port{
		currentPort,
	}

	newPortList := []nat.Port{
		newPort,
	}

	err, volumesList = factoryDocker.NewVolumeMount(
		[]iotmakerDocker.Mount{
			{
				MountType:   iotmakerDocker.KVolumeMountTypeBind,
				Source:      "C:\\static", //absolute or relative to this code
				Destination: "/static",    //folder inside container
			},
		},
	)
	if err != nil {
		panic(err)
	}

	err, _, _ = NewContainerFromRemoteServerChangeExposedPortAndVolumes(
		"server_delete_before_test:latest",
		"container_delete_before_test",
		"https://github.com/helmutkemper/iotmaker.docker.util.whaleAquarium.sample.git",
		[]string{},
		currentPortList,
		newPortList,
		volumesList,
		pullStatusChannel,
	)
	if err != nil {
		panic(err)
	}

	var resp *http.Response
	var site []byte
	resp, err = http.Get("http://localhost:8080")
	if err != nil {
		panic(err)
	}

	site, err = ioutil.ReadAll(resp.Body)
	if err != nil {
		panic(err)
	}

	err = resp.Body.Close()
	if err != nil {
		panic(err)
	}

	err = toolsGarbageCollector.RemoveAllByNameContains("delete")
	if err != nil {
		panic(err)
	}
}
```

### Explicando o código acima passo a passo

Essa parte do código imprime na saída padrão tudo o que o docker retorna e serve de 
debug.

```golang
	var pullStatusChannel = factoryDocker.NewImagePullStatusChannel()
	go func(c chan iotmakerDocker.ContainerPullStatusSendToChannel) {

		for {
			select {
			case status := <-c:
				fmt.Printf("image pull status: %+v\n", status)

				if status.Closed == true {
					fmt.Println("image pull complete!")
                    return
				}
			}
		}

	}(*pullStatusChannel)
```

O código de exemplo é um servidor simples rodando na porta 3000, e essa parte muda a 
porta 3000 para a porta 8080.

Perceba que pode haver várias portas no array.

```golang
	currentPort, err := nat.NewPort("tcp", "3000")
	if err != nil {
		panic(err)
	}

	newPort, err := nat.NewPort("tcp", "8080")
	if err != nil {
		panic(err)
	}

	currentPortList := []nat.Port{
		currentPort,
	}

	newPortList := []nat.Port{
		newPort,
	}
```

Define a pasta **/static** dentro container como sendo a pasta **C:\\static** do seu
computador.

```golang
	err, volumesList = factoryDocker.NewVolumeMount(
		[]iotmakerDocker.Mount{
			{
				MountType:   iotmakerDocker.KVolumeMountTypeBind,
				Source:      "C:\\static", //absolute or relative to this code
				Destination: "/static",    //folder inside container
			},
		},
	)
	if err != nil {
		panic(err)
	}
```

Pega o projeto contido no endereço 
[https://github.com/helmutkemper/iotmaker.docker.util.whaleAquarium.sample.git](https://github.com/helmutkemper/iotmaker.docker.util.whaleAquarium.sample.git) 
do git e monta a imagem, depois, inicializa o container.

Caso o seu repositório seja privado, use um token do github e monta a URL assim
[https://x-access-token:__TOKEN__@helmutkemper/iotmaker.docker.util.whaleAquarium.sample.git](https://x-access-token:__TOKEN__@helmutkemper/iotmaker.docker.util.whaleAquarium.sample.git)

```golang
	err, _, _ = NewContainerFromRemoteServerChangeExposedPortAndVolumes(
		"server_delete_before_test:latest",
		"container_delete_before_test",
		"https://github.com/helmutkemper/iotmaker.docker.util.whaleAquarium.sample.git",
		[]string{},
		currentPortList,
		newPortList,
		volumesList,
		pullStatusChannel,
	)
	if err != nil {
		panic(err)
	}
```

Seria o código da sua aplicação de teste.

```golang
	var resp *http.Response
	var site []byte
	resp, err = http.Get("http://localhost:8080")
	if err != nil {
		panic(err)
	}

	site, err = ioutil.ReadAll(resp.Body)
	if err != nil {
		panic(err)
	}

	err = resp.Body.Close()
	if err != nil {
		panic(err)
	}
```

apaga tudo o que tiver a palavra 'delete' no nome.

```golang
	err = toolsGarbageCollector.RemoveAllByNameContains("delete")
	if err != nil {
		panic(err)
	}
```

### Funciona não é sinonimo de está correto

Um grande problema do container para microsserviços é o fato dele atolar o servidor 
com imagens gigantescas, então, preste atenção nesse dockerfile.

```dockerfile
FROM golang:alpine3.12 as builder

RUN mkdir /app
RUN chmod 700 /app

COPY . /app

# import golang packages to be used inside image "scratch"
ARG CGO_ENABLED=0
RUN go build -o /app/main /app/main.go

FROM scratch

COPY --from=builder /app/ .

VOLUME /static
EXPOSE 3000

CMD ["/main"]
```

Para reduzir o tamanho, dividimos a fabricação da imagem em várias etapas, sempre que 
necessário.

A ideia básica é: depois da imagem construída, ela tem um monte de coisas desnecessárias
que só ocupam espaço no servidor.

Por isto, a primeira linha cria uma imagem e dá a ela o nome de construtor.

```dockerfile
FROM golang:alpine3.12 as builder
```

A ideia básica é instalar e executar tudo o que for necessário nessa imagem, como você
faria na mão, rodando comando por comando.

Depois de tudo instalado, necessitará compilar o seu aplicativo Golang, e aqui vai o pulo 
do gato:

```dockerfile
ARG CGO_ENABLED=0
RUN go build -o /app/main /app/main.go
```

A linha **ARG CGO_ENABLED=0** diz ao compilador para deixar a sua aplicação Golang com
tudo o que ela necessitar para funcionar dentro do pacote binário, sem depender do 
sistema operacional, assim, podemos usar uma imagem de sistema operacional bem mais 
simples, ocupando menos espaço no servidor.

Para finalizar, a imagem do **scratch** tem tamanho mínimo, apenas com o básico para o 
[**projeto do Scratch**](https://scratch.mit.edu/) rodar.

```dockerfile
FROM scratch

COPY --from=builder /app/ .

VOLUME /static
EXPOSE 3000

CMD ["/main"]
```

Basicamente, a imagem do Golang tem o compilador Go e uma série de suportes para poder 
executar o comando de build, mas, este suporte ocupa espaço e não é necessário depois do
projeto compilado, então, pode ser descartado.

### Pulo do gato

Você pode usar os comandos abaixo para rodar um docker de nome **test** no seu terminal
e fazer a instalação passo a passo nele, antes de partir para o dockerfile

```shell
docker run --rm --name test -d golang:alpine3.12 tail -f /dev/null
docker exec -it test sh
```

> Cuidado com o **--rm**, ele vai remover o container quando você sair dele.

Boa Sorte!
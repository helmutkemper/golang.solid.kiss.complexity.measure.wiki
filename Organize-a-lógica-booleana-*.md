Como você já é programador, então, já deve conhecer o trabalho de George Boole (2 de 
novembro de 1815 — Ballintemple, 8 de dezembro de 1864).

Basicamente, ele expressou matematicamente uma forma de simplificar quando temos uma 
lista de condições, todas na base do tudo ou nada, e hoje ele sempre é lembrado no true / 
false pelo tipo **bool**.

Tem ainda o trabalho de Edward W. Veitch, hoje mais conhecido como **Mapa de Karnaugh**, 
uma forma visual para simplificar quando temos uma série de condições, todas na base do 
true / false.

Falo sobre eles, antes de começar, pois, é bom conhecer, e pode ser bem útil na hora 
simplificar condições complexas.

Voltando para o dia a dia, à ideia do trabalho 
[**Cognitive Complexity**](http://www.literateprogramming.com/mccabe.pdf) 
do **Sr Thomas J. McCabe** e o **Kiss - Keep It Stupid Simple / Keep It Simple, Stupid!**,
é sempre nos lembrar de facilitar o entendimento do código, e nesse ponto, as vezes vejo 
umas lógicas booleanas bem complexas em códigos, e sei que nem sempre dá para escapar 
delas, mas, podemos reescrever o código a ponto de tentar simplificar o entendimento.

Veja um exemplo real, onde **volumeData.UsageData** é um ponteiro, e como todo ponteiro 
obrigatoriamente deve ser testado para **nil**:
```golang
    err, volumes = dockerSys.VolumeList()
    for _, volumeData := range volumes {
      if volumeData.UsageData == nil || (volumeData.UsageData != nil && volumeData.UsageData.RefCount == -1) {
        err = dockerSys.VolumeRemove(volumeData.Name)
        if err != nil {
          return
        }
      }
    }
```

A linha 

```golang
    volumeData.UsageData == nil || (volumeData.UsageData != nil && volumeData.UsageData.RefCount == -1)
```

é um belo exemplo de como pode ser simplificada, de duas formas diferentes a sua escolha:

A primeira, separando os casos e deixando o código mais claro:
```golang
    err, volumes = dockerSys.VolumeList()
    for _, volumeData := range volumes {
    var caseA = volumeData.UsageData == nil
    var caseB = volumeData.UsageData != nil && volumeData.UsageData.RefCount == -1
    if caseA || caseB {
      err = dockerSys.VolumeRemove(volumeData.Name)
      if err != nil {
        return
      }
    }
}
```

A segunda, removendo verificações desnecessárias:
```golang
  err, volumes = dockerSys.VolumeList()
  for _, volumeData := range volumes {
    if volumeData.UsageData != nil && volumeData.UsageData.RefCount == -1 {
      counterUnreferencedVolumes += 1
    }
  }
```

Nesse caso, como o **if** está alinhado, o Golang vai verificar o primeiro caso e decidir 
se aborta ou não a verificação do resto da lógica. Algo equivalente à:
```golang
  err, volumes = dockerSys.VolumeList()
  for _, volumeData := range volumes {
    if volumeData.UsageData == nil {
      continue
    }
    if volumeData.UsageData.RefCount == -1 {
      counterUnreferencedVolumes += 1
    }
  }
```

A ideia básica é sempre a mesma, deixe o código mais fácil de ser entendido e modificado.

### Ponteiros contidos em struct

O tipo **Volume** do projeto [**Moby**](https://github.com/moby/moby) tem dentro dele um
ponteiro para o tipo **UsageData**, e todo ponteiro, quando não é usado, tem valor **nil** e
deve **SEMPRE** ser testado para **nil**, ou as vezes, o código vai funcionar, as vezes
vai travar.

```Golang
type Volume struct {

	// Date/Time the volume was created.
	CreatedAt string `json:"CreatedAt,omitempty"`

	// Name of the volume driver used by the volume.
	// Required: true
	Driver string `json:"Driver"`

	// User-defined key/value metadata.
	// Required: true
	Labels map[string]string `json:"Labels"`

	// Mount path of the volume on the host.
	// Required: true
	Mountpoint string `json:"Mountpoint"`

	// Name of the volume.
	// Required: true
	Name string `json:"Name"`

	// The driver specific options used when creating the volume.
	// Required: true
	Options map[string]string `json:"Options"`

	// The level at which the volume exists. Either `global` for cluster-wide, or `local` for machine level.
	// Required: true
	Scope string `json:"Scope"`

	// Low-level details about the volume, provided by the volume driver.
	// Details are returned as a map with key/value pairs:
	// `{"key":"value","key2":"value2"}`.
	//
	// The `Status` field is optional, and is omitted if the volume driver
	// does not support this feature.
	//
	Status map[string]interface{} `json:"Status,omitempty"`

	// usage data
	UsageData *VolumeUsageData `json:"UsageData,omitempty"`
}
```

```Golang
type VolumeUsageData struct {

	// The number of containers referencing this volume. This field
	// is set to `-1` if the reference-count is not available.
	//
	// Required: true
	RefCount int64 `json:"RefCount"`

	// Amount of disk space used by the volume (in bytes). This information
	// is only available for volumes created with the `"local"` volume
	// driver. For volumes created with other volume drivers, this field
	// is set to `-1` ("not available")
	//
	// Required: true
	Size int64 `json:"Size"`
}
```

Por isto, o código abaixo é errado e as IDEs costumam passar batido por ele. **CUIDADO!**
```golang
  err, volumes = dockerSys.VolumeList()
  for _, volumeData := range volumes {
    if volumeData.UsageData.RefCount == -1 {
      counterUnreferencedVolumes += 1
    }
  }
```

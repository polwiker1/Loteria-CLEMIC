# Loteria CLEMIC

Prepiloto de loteria institucional con trazabilidad publica, pools locales por cooperativa y seleccion de ganadores usando Chainlink VRF v2.5.

> La idea no es que blockchain reemplace a una loteria oficial. La propuesta es que una institucion regulada pueda sumar una capa verificable para hacer mas transparente el sorteo, el pozo y la seleccion de ganadores.

## Concepto

Este proyecto explora un modelo donde una loteria oficial podria ofrecer una experiencia vinculada al pago de servicios publicos.

Por ejemplo: una persona paga una factura de luz a traves de una loteria autorizada. El monto real de la factura se destina a la cooperativa electrica, mientras que un redondeo o aporte voluntario forma parte de un pool de premios local.

Cada cooperativa tendria su propio pool. Los usuarios de una cooperativa participan entre si, sin mezclarse con usuarios de otras zonas o instituciones.

```text
Usuario paga factura
        |
        v
Loteria oficial procesa el pago
        |
        +--> Monto factura ---------> Cooperativa
        |
        +--> Redondeo voluntario ---> Pool local
                                      |
                                      v
                              Chainlink VRF v2.5
                                      |
                                      v
                           3 ganadores auditables
```

## Por que blockchain

Blockchain no resuelve por si sola la parte legal, operativa o comercial de una loteria. Ese rol deberia seguir en manos de una entidad autorizada.

El aporte tecnico esta en la capa de confianza:

- trazabilidad publica del pozo;
- reglas programables;
- eventos verificables;
- seleccion auditable de ganadores;
- autonomia parcial del proceso de sorteo;
- separacion de pools por cooperativa o comunidad.

## Chainlink VRF v2.5

El contrato usa Chainlink VRF v2.5 para solicitar numeros aleatorios verificables. Esto permite que la seleccion de ganadores no dependa de una decision manual ni de una fuente de aleatoriedad privada.

En una version institucional, este componente podria permitir que usuarios, auditores y terceros verifiquen publicamente que el sorteo fue ejecutado bajo las reglas acordadas.

## Estado del prepiloto

Este repositorio contiene una prueba tecnica construida con Foundry.

El contrato actual implementa:

- rondas independientes de loteria;
- compra de tickets;
- cantidad maxima de tickets por jugador;
- minimo de participantes;
- solicitud de sorteo via Chainlink VRF v2.5;
- seleccion de hasta tres ganadores;
- distribucion del premio en 50%, 30% y 20%;
- comision de protocolo configurable;
- reembolso si no se alcanza el minimo de participantes;
- tests unitarios y fuzz tests.

El contrato principal esta en:

```text
src/Lottery.sol
```

Los tests estan en:

```text
test/LotteryTest.t.sol
```

## Modelo por cooperativa

La idea central no es crear un pool unico para todos los usuarios.

El modelo propuesto separa cada comunidad:

- Cooperativa A tiene su propio pool.
- Cooperativa B tiene su propio pool.
- Cooperativa CLEMIC podria tener su propio pool.

Esto permite que la participacion sea local, trazable y mas facil de comunicar. Tambien ayuda a que cada institucion pueda tener reglas, tiempos, montos y condiciones propias.

## Arquitectura esperada

Una version real no deberia publicar datos personales ni facturas individuales en blockchain.

Un modelo mas prudente seria:

- sistema off-chain para facturas, usuarios, pagos y datos personales;
- hash o resumen auditable de la ronda;
- smart contract para administrar el pool, solicitar VRF y publicar resultados;
- loteria oficial como operador legal;
- cooperativa como integrador del servicio facturado;
- auditoria externa sobre reglas, fondos y ejecucion.

## Limitaciones

Este proyecto es un prepiloto tecnico y conceptual.

No es una propuesta legal cerrada, no esta auditado y no esta listo para manejar fondos reales.

Antes de cualquier implementacion productiva seria necesario validar:

- marco legal de juegos de azar y sorteos;
- autorizacion de la entidad operadora;
- tratamiento impositivo;
- terminos y condiciones para usuarios;
- privacidad y proteccion de datos;
- custodia de fondos;
- auditoria de contratos inteligentes;
- integracion con medios de pago y sistemas de facturacion.

## Instalacion

Clonar el repositorio:

```shell
git clone https://github.com/polwiker1/Loteria-CLEMIC.git
cd Loteria-CLEMIC
```

Instalar submodulos:

```shell
git submodule update --init --recursive
```

## Uso

Compilar:

```shell
forge build
```

Ejecutar tests:

```shell
forge test
```

Ejecutar tests con mas detalle:

```shell
forge test -vvv
```

## Dependencias

El proyecto usa:

- Foundry;
- forge-std;
- OpenZeppelin Contracts;
- Chainlink Brownie Contracts.

Imports principales de Chainlink:

```solidity
import {VRFConsumerBaseV2Plus} from "chainlink-brownie-contracts/contracts/src/v0.8/vrf/dev/VRFConsumerBaseV2Plus.sol";
import {VRFV2PlusClient} from "chainlink-brownie-contracts/contracts/src/v0.8/vrf/dev/libraries/VRFV2PlusClient.sol";
```

Mock usado en tests:

```solidity
import {VRFCoordinatorV2_5Mock} from "chainlink-brownie-contracts/contracts/src/v0.8/vrf/mocks/VRFCoordinatorV2_5Mock.sol";
```

## Roadmap conceptual

Posibles proximos pasos:

- adaptar el contrato al modelo de pools por cooperativa;
- separar roles de operador, auditor y administrador;
- agregar soporte para campanas o sorteos institucionales;
- modelar aportes por redondeo de factura;
- publicar hashes de lotes off-chain;
- mejorar eventos para auditoria publica;
- disenar una demo visual del flujo de pago, pool y sorteo;
- preparar una version para revision legal y auditoria tecnica.

## Publicacion inicial

Este proyecto nace como una exploracion sobre el cruce entre servicios publicos, loterias oficiales y blockchain:

> usar blockchain como infraestructura de confianza para sorteos institucionales vinculados a pagos reales.

Repositorio:

```text
https://github.com/polwiker1/Loteria-CLEMIC
```

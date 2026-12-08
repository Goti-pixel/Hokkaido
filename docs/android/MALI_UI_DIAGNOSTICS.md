# Diagnóstico da interface no POCO X6 Pro

Use o APK experimental com pacote `dev.lichii.android.mali`. Abra o app uma vez para criar o diretório de dados. Selecione explicitamente o motor Hokkaido e mantenha fixos jogo, atualização, cena, opções por jogo, driver Vulkan e número de workers. Mantenha o cache existente e anote se o crash apareceu durante o carregamento, durante o jogo, na volta do segundo plano ou na saída.

## Experimentos

Selecione um modo por execução. A camada por software rasteriza apenas a View escolhida. O HWUI ainda pode compor o resultado e o jogo continua na superfície Vulkan. O modo só é lido ao recriar a tela de emulação.

| Conteúdo de `mali-ui-test.txt` | O que muda |
| --- | --- |
| `baseline` | Somente marcadores de diagnóstico |
| `stats-software` | Overlay de desempenho, incluindo FPS e contador de shaders quando habilitados |
| `soc-software` | Overlay de temperatura e informações do SoC |
| `controls-software` | Controles virtuais, mantendo entrada e eventos de toque |
| `progress-software` | Somente a barra de progresso |
| `loading-software` | Painel de carregamento inteiro, incluindo a barra, textos, imagem e fundo. Use após testar a barra isoladamente |

Use primeiro o baseline com os componentes visíveis nas mesmas condições do crash. Se um modo alterar a reprodução, volte ao baseline e repita o par algumas vezes. Uma mudança de frequência pode indicar rasterização ou timing. Para separar desenho de atualização de dados, faça outra rodada com o componente desabilitado pela opção normal do app, quando houver. Repita a série com PanVK separadamente se esse driver estiver disponível no aparelho.

```sh
adb shell am force-stop dev.lichii.android.mali
adb shell 'printf "%s\n" baseline > /sdcard/Android/data/dev.lichii.android.mali/files/mali-ui-test.txt'
adb logcat -b all -v epoch > hokkaido-baseline.log
```

Com a captura rodando, inicie o jogo e reproduza a falha. Encerre a captura e registre `adb shell dumpsys activity exit-info dev.lichii.android.mali`. Guarde também o log do emulador e o tombstone completo, se o Android o disponibilizar. Use os carimbos de tempo do logcat e o PID para alinhar `HokkaidoMaliUI`, o primeiro aviso sobre o comando 903, o fallback e o sinal do `RenderThread`. O fallback suprime repetições do mesmo comando por processo. Os marcadores incluem o valor global e o valor efetivo de workers quando a emulação começa.

Para desativar o diagnóstico, remova apenas o arquivo `mali-ui-test.txt` e volte a abrir a emulação.

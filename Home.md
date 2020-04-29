# 1. Zanim zaczniesz

Aby uruchomić przykładowy kod przedstawiany w tym rozdziale, potrzebujesz JDK 1.5 lub nowszej. Netty jest w zależnościach projektu. Gradle pobierze Ci wersję 4.1.49.

W miarę czytania możesz mieć dodatkowe pytania. 
Zwróć się do społeczności projektu Netty i wskaż niedokładne informacje, błędy gramatyczne, literówki oraz pomysły na poprawę dokumentacji.

# 2. Tworzenie Discard Servera

Najprostszym protokołem na świecie nie jest 'Hello, World!' lecz [DISCARD](https://tools.ietf.org/html/rfc863). To protokół, który ignoruje wszystko co do niego wysyłasz, bez odpowiedzi.

Aby zaimplementować protokół DISCARD potrzebujemy tylko ignorować wszystkie otrzymane dane. Zacznijmy od zaimplementowania handlera. W hadlerze przetwarzamy zdarzenia I/O, wygenerowane przez Netty'ego.

    package io.netty.example.discard;

    import io.netty.buffer.ByteBuf;
    import io.netty.channel.ChannelHandlerContext;
    import io.netty.channel.ChannelInboundHandlerAdapter;   
      
    public class DiscardServerHandler extends ChannelInboundHandlerAdapter{ //1
     
      @Override
      // w Netty'm 3 to się nazywało: messageReceived i otrzymywało ctx oraz MessageEvent e - teraz, w Netty'm 4: Object msg
      public void channelRead(ChannelHandlerContext ctx, Object msg) { //2
        // Discard the received data silently.
        ((ByteBuf) msg).release(); // 3
      }
     
      @Override
      // w Netty'm 3 ta metoda otrzymywała ctx i obiekt własnego wyjątku Netty'ego: ExceptionEvent e, z którego wyciągało się Throwable cause, tzn.: Throwable cause = e.getCause(); 
      public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {//4
        cause.printStackTrace();       
          
        //e.getChannel().close(); // Netty 3
        ctx.close();              // Netty 4
      }
    }

1. DiscardServerHandler rozszerza ChannelInboundHandlerAdapter, klasę implementującą interfejs ChannelHandler, dostarczającą pustych implementacji metod abstrakcyjnych ChannelHandlera. Dzięki temu my nie musimy pisać tych pustych implementacji metod, tzn. możemy tylko przesłonić @Override te metody, które chcemy zmienić.
1. Przesłaniamy metodę channelRead(). Tę metodę wywołuje Netty, gdy dostał nowe dane od klienta. Typ jest Object. W tym przypadku typ będzie ByteBuf. Tam będą dane dla nas.
1. Aby zaimplementować protokół DISCARD, handler ma zignorować otrzymane dane. ByteBuf jest obiektem, który zlicza referencje, tzn. programista musi w handlerze na koniec przetwarzania jawnie wywołać metodę .release(); To MUSI być!
1. Metoda exceptionCaught jest po to, że może chcesz np. zebrać wszelkie dostępne info i rzucić do logów info o tym co się posypało. W Netty'm 3 ta metoda dostawała ExceptionHandlera. W javadoc'u tej klasy są opisane eventy [ExceptionEvent](https://netty.io/3.10/api/index.html?org/jboss/netty/channnelExceptionEvent.html).

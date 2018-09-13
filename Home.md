# Co to jest?
Aplikacja stworzona na potrzeby pracy inżynierskiej. Jej głównym założeniem było umożliwienie połączenie Voice over IP  z adaptacją kodeka do aktualnie panujących warunków sieciowych pomiędzy dwoma użytkownikami w sieci lokalnej.
# Zasada działania
Aplikacja oparta jest o bibliotekę android.net.rtp oraz o architekturę klient-serwer protokołu TCP. Po nawiązaniu połączenia VoIP jeden z uczestników rozmowy inicjuje testowanie możliwości łącza metodą Round Trip Delay poprzez wysłanie porcji danych na drugie urządzenia. Metoda ta pozwala oszacować dostępna przepustość na podstawie, której podczas połączenia ustawiany jest jeden z czterech dostępnych kodeków audio:
* AMR
* GSM-FR
* GSM-EFR
* G.711u

Do każdego z kodeków przypisana jest  wartość przepustowości zgodna z [cisco](www.ciscopress.com/articles/article.asp?p=357102). Podczas połączenai czynność ta jest cyklicznie powtarzana. Podczas gdy warunki sieciowe ulegną zmianie, zmianie ulega również kodek
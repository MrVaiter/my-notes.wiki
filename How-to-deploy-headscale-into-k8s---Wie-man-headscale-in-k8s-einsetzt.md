# Einsatz von Headscale auf einem Kubernetes-Cluster

Grüße an die verlorenen Seelen, die sich mit der Installation von Headscale auf ihrem k8s-Cluster beschäftigen mussten. Wenn dieser Artikel einer der ersten war, auf den Sie gestoßen sind, kann ich Sie beglückwünschen. Die im Folgenden beschriebene Methode ist ein gültiger Weg, um ein VPN auf Ihrem Cluster zu installieren. Zumindest ab dem 02.04.2025. 

Ich werde versuchen, so viele Details wie möglich zu nennen, da ich im Moment zwischen 2 Gruben balanciere: der „Ich habe etwas automatisiert, das nicht benutzerabhängig sein sollte“-Grube und der „Wenn das Opfer beabsichtigt, Headscale zu verwenden, dann hat es Kenntnisse im Bearbeiten von Vorlagen oder Werten“-Grube. Die Hauptsache ist, dass ich einen „Rahmen“ geschaffen habe, der als Ausgangspunkt dienen kann, wenn irgendwo im Bereitstellungsprozess Fehler auftreten. 

Die Situation, in der ich mich damals befand, erforderte, dass ich meinen eigenen Satz von .yaml-Dateien erstellte. Wie Sie sich vorstellen können, war das eine ziemliche Hämorrhoide, denn ich musste dafür sorgen, dass die Namen, Bezeichnungen usw. korrekt zugewiesen wurden. Deshalb habe ich beschlossen, alle Dateien in ein Steuerdiagramm zu verpacken. Das sollte die Kopfschmerzen in unserem ohnehin schon schwierigen Leben verringern. Nun, das ist eine Menge Text, den niemand liest, weil wir immer zum Anfang des Codes oder der Skripte scrollen. Und los geht's!

***

## 1. Installieren das Helm Chart

Installieren Sie das helm chart auf dem entsprechenden Cluster im gewünschten Namespace:

_Ändern Sie den Befehl, falls nötig!_

```bash
  helm upgrade --install --namespace <chart_namespace> --create-namespace --wait <chart_name> .
```
Nachdem alle Ressourcen geladen wurden, wurde der „...-subnet-router“-Einsatz abfallen. Früher oder später wird ein Error oder CrashLoopBackoff Fehler erscheinen. Und das Backend wird ebenfalls mit dem gleichen Fehler spammen. 

**DAS IST NORMAL. **

Wir werden es später beheben. 

***

## 2. Zugriff auf das UI-Toolkit erhalten

Mit dem Command ***kubectl get ingress*** können Sie auf alle definierten Ingresses zugreifen (ich habe sie ...-ui und ...-api genannt). Wenn Sie alles korrekt in values.yaml angegeben haben, haben Sie Zugriff auf die Benutzeroberfläche. Damit sie richtig funktioniert, müssen Sie sie richtig konfigurieren, also gehen Sie in den Bereich **Settings**. 

Linkes Menü -> Settings -> Server Settings

Fügen Sie in das Feld**„Headscale URL“** die Root-Adresse der gleichen Website ein, ohne /web...

Im Feld **„Headscale API key“** müssen Sie den im Backend generierten API-Schlüssel einfügen. Führen Sie die folgenden Schritte im Terminal aus: 

```bash
  kubectl exec <pod_name> -- headscale api create
```
Fügen Sie den generierten Schlüssel in die gewünschte Zelle ein und klicken Sie auf **„Save API Key“**.  Wenn alles richtig gemacht wurde, wird die Website keinen Autorisierungsfehler mehr ausgeben. Ein möglicher Fehler kann in diesem Stadium die Headscale-URL sein. Prüfen Sie daher sorgfältig, ob Sie die URL für die UI einfügen, die mit https://... beginnt.

***

## 3. Schlüssel für den Benutzer und den Router erstellen

Es gibt zwei Möglichkeiten, die folgenden Schritte durchzuführen:
* Über die Benutzeroberfläche
* Verwendung von Befehlen im Terminal

***Beginnen wir mit der UI.*** Gehen Sie zunächst in den Bereich **User view** und klicken Sie auf die Schaltfläche „+ New User“. In dem sich öffnenden Feld geben Sie den Namen des neuen Benutzers ein und klicken auf „✔“. Vergessen Sie auch nicht, einen neuen Benutzer für den Router anzulegen.

Nachdem die gewünschte Anzahl von Benutzern angezeigt wird, müssen Sie für jeden von ihnen einen Vorautorisierungsschlüssel erstellen. Klicken Sie dazu auf den Namen des neu angelegten Benutzers. In der sich öffnenden Registerkarte klicken Sie auf **“Preauth Keys +”**, wählen die Gültigkeitsdauer des Schlüssels und die erforderlichen Attribute aus und klicken auf **„Create Preauth Key“**. Ich persönlich empfehle die Einstellung des Attributs **„reusable“**.

Wiederholen Sie den Vorgang für jeden Benutzer. 

***Der zweite Weg.*** 
Führen Sie die folgenden Befehle im Terminal aus.
Erstellen Sie Benutzer:

```bash
  kubectl exec <pod_name> -- headscale users create subnet-router
  kubectl exec <pod_name> -- headscale users create user
```
Vorautorisierungsschlüssel erstellen:

```bash
  kubectl exec <pod_name> -- headscale preauthkey create -u subnet-router --reusable
  kubectl exec <pod_name> -- headscale preauthkey create -u user --reusable
```
Es ist auch möglich, die Gültigkeitsdauer dieser Schlüssel mit dem Parameter **--expiration 24h** oder mit einem anderen Wert zu konfigurieren. Der Standardwert ist **1h**.

***

## 4. Bearbeiten Sie die Datei custom values.yaml

Die Umgebungsvariablen sind hauptsächlich für die Einrichtung des Routers verantwortlich. Wir sind an den folgenden 2 interessiert: 
* **TS_AUTHKEY**: Hier müssen Sie den vorgenerierten Preauth-key für den Subnetz-Router einfügen (den Namen des Benutzers, den Sie in Schritt 2 für den Router erstellt haben).
* **TS_EXTRA_ARGS**: Dies beinhaltet Parameter, die theoretisch auch als separate Umgebungsvariablen existieren. 
  * **--login-server**: Hier müssen Sie den Servicenamen für den Backend-Teil von headscale im Format „http://<service_name>:47239“ angeben;
  * **--advertise-routes**: hier müssen Sie IP-Bereiche für Pods und Dienste angeben, getrennt durch Kommas ohne Einrückung;

Nachdem wir die Daten bearbeitet haben, aktualisieren wir unsere Hilfstabelle mit dem Befehl: 

```bash
  helm upgrade --install --namespace <chart_namespace> --create-namespace --wait <chart_name> .
```

Überprüfen Sie die Routerverbindung auf der Registerkarte **„Device View“**. 

**ACHTUNG!**

Nachdem Sie den Router angeschlossen haben, müssen Sie sein Routing manuell aktivieren. Klicken Sie dazu auf den Namen des Geräts, gehen Sie zum Abschnitt **„Device Routes**“ und klicken Sie auf die Schaltflächen **„Pending“** neben jeder gewünschten Route. 

Außerdem müssen Sie die Konfiguration in der Variablen headscaleConfig ändern. In dem Abschnitt:
```yaml
dns:
  nameservers:
    global:
      - 1.1.1.1
      - 1.0.0.1
    split:
      svc.cluster.local:
        - 10.43.0.10
```

Sie müssen den Eintrag svc.cluster.local von 10.43.0.10 auf die Adresse des DNS-Auflösers Ihres Knotens ändern. Dies kann wie folgt gemacht werden: 
```bash
  kubectl get svc -A | grep dns
```

***

## 5. Verbinden des Benutzers

Mit dem folgenden Befehl und dem generierten Vorautorisierungsschlüssel verbinden wir unser Gerät mit dem VPN-Netzwerk:

```bash
  sudo tailscale up --login-server=https://<ingress_api> --auth-key=<PreauthKey> --accept-routes --accept-dns
```

Der Befehl hat keine Ausgabe, aber ein Eintrag über die neue Geräteverbindung erscheint in den Backend-Protokollen. 
Wenn der Befehl hängen bleibt und keine Ausgabe erzeugt, bedeutet dies, dass einige der Daten ungültig sind. Überprüfen Sie diese und sehen Sie sich auch die Backend-Protokolle an. 

Wenn das Backend keine Benachrichtigungen ausgibt, bedeutet dies, dass der Datenverkehr den Container nicht erreicht. Überprüfen Sie die Service- und Ingress-Einstellungen. Es ist wichtig sicherzustellen, dass die Ports richtig zugeordnet sind. 

***

## 6. Überprüfen.

Sie können die Gültigkeit der Verbindung mit den folgenden Befehlen überprüfen: 

```bash
  kubectl get pods -owide
  ping <pod_ip>

  kubectl get svc
  curl -v <svc_ip>
```

Wenn der Benutzer die IP-Adresse anpingen und Inhalte von Ressourcen empfangen kann, dann war die Verbindung erfolgreich und das VPN funktioniert. Der nächste Schritt ist die Überprüfung der DNS-Erkennung. Der Benutzer sollte Inhalte von jedem Dienst über dessen vollständigen DNS-Namen empfangen können. Dies wird mit dem folgenden Befehl durchgeführt:

```bash
  kubectl get svc
  curl -v <svc_name>.<svc_namespace>.svc.cluster.local
  nslookup <svc_name>.<svc_namespace>.svc.cluster.local
```

Es ist wichtig zu beachten, dass, wenn **curl** nicht funktioniert, es sehr wahrscheinlich ist, dass der **Tailscale-Client** des Benutzers das Problem ist. Sie können den Fehler mit dem Befehl ***tailscale status*** überprüfen.

Wenn ein Fehler im Zusammenhang mit IPv6 auftritt, müssen Sie diese Option mit dem folgenden Befehl deaktivieren:

```bash
  sudo tailscale set --netfilter-mode=off
```

Danach müssen Sie sich erneut mit dem VPN verbinden: 

```bash
  sudo tailscale down
  sudo tailscale up --login-server=https://<ingress_api> --auth-key=<PreauthKey> --accept-routes --accept-dns
```

Wenn das nicht hilft, versuchen Sie, die Version von tailscale auf eine andere zu ändern. Bitte beachten Sie, dass beim Einrichten des VPN festgestellt wurde, dass die Version 1.80.3 **NICHT STABIL** ist.

***

## Abschluss

Ich habe versucht, alle Schritte zusammenzufassen, die ich für die Bereitstellung und Konfiguration von Headscale auf einem k8s-Cluster unternommen habe. Ich bin mir aber bewusst, dass während des Einsatzes auch andere Fehler auftreten können. Das passiert immer.

Nichtsdestotrotz habe ich Ihnen eine Basis gezeigt, auf der Sie sinnvollerweise aufbauen können, um Ihnen die Zeit zu ersparen, die Sie mit dem Schreiben der .yaml-Dateien selbst verbracht hätten.

Ich hoffe, dies hilft Ihnen. Viel Spaß! 


![](https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHV1Z3k1eTgyZjllajk4ZXlicWlnaDRrNjk3NnM1NTkyaG53ZTdpZCZlcD12MV9zdGlja2Vyc19zZWFyY2gmY3Q9cw/l17M5uvfc1VosGUUP0/giphy.gif)


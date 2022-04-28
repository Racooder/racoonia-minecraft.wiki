# Applied Energistics

## ME System

[Applied Energistics](#) ermöglich es ein fortschrittliches Lagersystem zu bauen.
Aus einem [[ME Controller]], einem [[ME Drive]] und einem [[ME Terminal]] (oder einem [[ME Crafting Terminal]]) kann die einfachste Form eines ME Systems gebaut werden, worin Items gespeichert werden können und darin automatisch sortiert werden. Dies kann im Nachhinein noch erweitert werden und zum Beispiel [Auto-Crafting](Applied%20Energistics#Auto-Crafting) oder [Wireless Access](Applied%20Energistics#Wireless%20Access) hinzugefügt werden. Alle hinzugefügten Blöcke müssen mit [Kabeln](Applied%20Energistics#Kabel) mit dem [[ME Controller]] verbunden werden.

## Kabel

![[fluix_glass_cable.png]]

- Das [[Fluix ME Glass Cable]] ist das einfachste [Kabel](Applied%20Energistics#Kabel) das [Energie](Applied%20Energistics#Energie) und bis zu 8 [Channel](Applied%20Energistics#Channel) überträgt.
- Das [[Fluix ME Covered Cable]] hat keine Vorteile zum [[Fluix ME Glass Cable]]. Sie kann jedoch auch als ästhetische Alternative verwendet werden.
- Das [[Fluix ME Smart Cable]] funktioniert wie das [[Fluix ME Glass Cable]] zeigt jedoch durch leuchtende Streifen an wieviele [Channel](Applied%20Energistics#Channel) gerade in Verwendung sind.
- Der [[ME Toggle Bus]] funktioniert ähnlich wie das [[Fluix ME Glass Cable]] aber der Verbindungsstatus kann über Redstone umgeschaltet werden. Damit kann ein Abschnitt eines [ME-Netzwerks](Applied%20Energistics#ME%20System) abgetrennt werden. Wärend der [[ME Toggle Bus]] bei aktivem Signal die Verbindung aktiviert, sorgt der [[ME Inverted Toggle Bus]] für das umgekehrte Verhalten, indem die Verbindung stattdessen deaktiviert wird.
- Das [[Fluix ME Dense Coverd Cable]] überträgt bis zu 32 [Channel](Applied%20Energistics#Channel) und zeigt wie das [[Fluix ME Smart Cable]] die verwendeten [Channel](Applied%20Energistics#Channel) an, unterstützt aber nicht, wie kleinere Kabel, den [[ME Toggle Bus]].

## Channel

![[mecontroller.png]]

Die [ME Systeme](Applied%20Energistics#ME%20System) in [[Applied Energistics]] benötigen [Channels](Applied%20Energistics#Channel) um Geräte zu unterstützen die Dienste des Netzwerks nutzen. Für jeden Block den ein Signal durchqueren muss um sein Ziel zu erreichen verbraucht er $\frac{1}{128}$ [Energie (AE)](Applied%20Energistics#Energie). Durch das perfektionieren der Struktur eines [ME Netzwerks](Applied%20Energistics#ME%20System) kann so eine Menge [Energie](Applied%20Energistics#Energie) und Ressourcen gespart werden. Mehr Informationen sind [hier](https://appliedenergistics.github.io/features/me-network/channels) zu finden.

## Energie

![[energy_cell.png]]

[ME Netzwerke](Applied%20Energistics#ME%20System) benötigen [Energie](Applied%20Energistics#Energie) um zu funktionieren. Diese wird in AE pro Tick ($\frac{ae}{t}$) gemessen. Um das [System](Applied%20Energistics#ME%20System) mit [Energie](Applied%20Energistics#Energie) zu versorgen kann entweder eine [[Vibration Chamber]] verbunden oder ein [[Energy Acceptor]] genutzt werden um Energie Quellen kompatibler Mods genutzt werden.

In einer [[Energy Cell]] oder einer [[Dense Energy Cell]] können bis zu 200'000 bzw. 1'600'000 AE gespeichert werden. Sie akzeptieren [Energie](Applied%20Energistics#Energie) nicht direkt sondern erhöhen die Kapazität eines bereits existierenden [Systems](Applied%20Energistics#ME%20System).

[[Quarz Fiber]] kann genutzt werden um nur [Energie](Applied%20Energistics#Energie) ohne etwas anderes zwischen [ME Netzwerken](Applied%20Energistics#ME%20System) zu übertragen.

## Wireless Access

![[wireless_receiver.png]]

Auf ein [ME System](Applied%20Energistics#ME%20System) kann aus der Ferne kabellos über ein [[Wireless Terminal]] zugegriffen werden. Davor muss ein [[Wireless Access Point]] am [System](Applied%20Energistics#ME%20System) angebracht werden und das [[Wireless Terminal]] muss in einem [[ME Security Terminal]] mit dem [System](Applied%20Energistics#ME%20System) verbunden werden. Die Reichweite der Verbindung lässt sich durch das installieren von [Wireless Boostern](Wireless%20Booster.md) im [[Wireless Access Point]] erhöhen. Dies erhöht aber auch den [Energieverbrauch](Applied%20Energistics#Energie).

## Auto-Crafting

![[molecular_assembler.png]]

[[Applied Energistics]] ermöglicht es ein [ME System](Applied%20Energistics#ME%20System) automatisch, in Patterns gespeicherte Rezepte, craften zu lassen. Mehr Informationen darüber sind [hier](https://appliedenergistics.github.io/features/auto-crafting) zu finden.

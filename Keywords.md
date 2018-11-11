Keyword | Description | Field
--- | --- | ---
Autoplay | This card automatically plays itself when drawn. |  `AutoplayField.autoplay`
Fleeting | This card Purges and is removed from your deck on use. | `FleetingField.fleeting`
Grave | Start each combat with this card in your discard pile. | `GraveField.grave`
Purge | Removed until end of combat. Does NOT go to your exhaust pile. | `AbstractCard.purgeOnUse`
Retain | Not discarded at the end of your turn. | `AlwaysRetainField.alwaysRetain`
Snecko | When drawn, this card randomizes its cost. | `SneckoField.snecko`
Soulbound | Cannot be removed from your deck. | `SoulboundField.soulbound`
Startup | Triggers at the start of each combat. | `StartupCard` interface
Syr employs the concept that rendering to stages is done through a "Raster Engine". Each Raster Engine is built for the native platform that it will draw within.

The Raster Engine's job is deeper than just drawing. It will also maintain State parity, provide eventing, and animation hookups for the environment it's drawing to. 

Syr translates Class based JSX to an AST representation of the UI structure. This is transported over the bridge, and then built into a GUI.
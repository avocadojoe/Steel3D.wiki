Welcome to the Steel3D wiki!
# Basics
## Setting up Your class

Create a java class and make it extend `net.steel3d.core.Game`. it should look something like this


`
        package com.example.stuff;

        import net.steel3d.core.Game;

        public class WhateverYouWant extends Game{

	public WhateverYouWant(String title, String version) {
		super(title, version);
	}

	public void update(int delta) {
		
	}

	public void render() {
		
	}

	public void renderUI() {
		
	}

	public void init() {
		
	}
        }
`

then add your main method.
create a new a instance of your game inside your class and call the run() method with the wanted window size
`
         public static void main(String[]args){
          WhateverYouWant game = new WhateverYouWant("WhateverYouWantYourGamesNameToBe","YourGameVersion");
          game.run(new DisplayMode(1080,720));
         }
`

that will set up a basic window for your game.
# Basic Rendering

your class should look like this now:
`
       package com.example.stuff;

       public class WhateverYouWant extends Game{
	public WhateverYouWant(String title, String version) {
		super(title, version);
	}

	public void update(int delta) {
		
	}

	public void render() {
		
	}

	public void renderUI() {
		
	}

	public void init() {
		
	}

        public static void main(String[]args){
        WhateverYouWant game = new WhateverYouWant("WhateverYouWantYourGamesNameToBe","YourGameVersion");
        game.run(new DisplayMode(1080,720));
        }

        }
`

add a variable  `public Graphics graphics` import net.steel3d.graphics.Graphics (not java.awt.Graphics)
initilize variable inside init method
`       package com.example.stuff;

        import net.steel3d.graphics.Graphics;

        public class WhateverYouWant extends Game{
        
        public Graphics graphics;

	public WhateverYouWant(String title, String version) {
		super(title, version);
	}

	public void update(int delta) {
		
	}

	public void render() {
		
	}

	public void renderUI() {
		
	}

	public void init() {
	graphics = new Graphics();
	}

        public static void main(String[]args){
         WhateverYouWant game = new WhateverYouWant("WhateverYouWantYourGamesNameToBe","YourGameVersion");
         game.run(new DisplayMode(1080,720));
        }

       }
`

play around with the graphics methods inside render() method

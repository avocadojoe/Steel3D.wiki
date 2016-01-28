use net.steel3d.util.OBJLoader and net.steel3d.graphics.Graphics
`
        package com.example.stuff;

        import net.steel3d.core.Game;
        import net.steel3d.graphics.Graphics;
        import net.steel3d.graphics.Mesh;
        import net.steel3d.util.OBJLoader;

        public class WhateverYouWant extends Game{
      
        public Graphics graphics;
        public Mesh model;

	public WhateverYouWant(String title, String version) {
		super(title, version);
	}

	public void update(int delta) {
		
	}

	public void render() {
		graphics.drawModel(0, 0, 0 ,model);
	}

	public void renderUI() {
		
	}

	public void init() {
		graphics = new Graphics();
                model = OBJLoader.loadOBJ("/com/example/stuff/mesh.obj");
	}
        }
`
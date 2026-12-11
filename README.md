# Instructions
This repository serves a reference template for creating SparkFun hookup guide.


## Update Documentation Files
These values should be searched and replaced in the repository's files:


- `copyright_year`
- `insert_github_repo_name`
- `SparkFun Product Name`
- `product-url`
- `SparkFun SKU`
- `Manufacturer Name`
- `Product Component Name`
- `Arduino Library Name`
- `arduino_library-url`


These files need to be removed, replaced, or updated in the repository, based on the new board design files and images:


- `banner-repo.png`
	- Update from `static/img/banner.psd` file
- `README.md`
	- Replace with the `README-TEMPLATE.md` file; a template for the repository's typical `README.md` file
- `static/`
	- `3d_model/`
		- `cad_model.step`
		- `poster.png`
		- `web_model.glb`
	- `board_files/`
		- `dimensions.pdf`
		- `dimensions.png`
		- `kicad_files.zip`
		- `schematic.pdf`
	- `component_documentation/`
		- Replace datasheets as necessary
	- `img/`
		- `banner.psd`
			- Update with product details; add in product image as a layer h=500px
			- Export respective images:
				- `./banner-hookup_guide.png`
				- `./banner-quick_start.png`
				- `~/banner-repo.png`
		- `qwiic/`
			- Just a placeholder for the Qwiic banner images in `docs/hardware/overview.md`; remove as necessary
	-`usb_driver/`
		- Just a placeholder example; remove as necessary


The `docs/` directory contains the markdown files used to create the hookup guide's content. Any content should be added or replaced in the template files already in that directory.



## Using Docusaurus
For details on using Docusaurus, please refer to thier [documentation](https://docusaurus.io/docs).


- Formatting
	- General: The hookup guide content should be written in [`MDX`](https://mdxjs.com/table-of-components/), a derivative of markdown. It is mostly the same as markdown with a few caveats.
	- [Admonitions](https://docusaurus.io/docs/markdown-features/admonitions)
	- [Including Assets](https://docusaurus.io/docs/markdown-features/assets)
	- [Hyperlinks](https://docusaurus.io/docs/markdown-features/links)
	- [Equations](https://docusaurus.io/docs/markdown-features/math-equations) - Uses [`KaTeX`](https://katex.org/)
	- [Diagrams](https://docusaurus.io/docs/markdown-features/diagrams) - Based on [`mermaid.js`](https://mermaid.js.org/)





## Preview Hookup Guide
For instructions on serving the documentation webpage locally on your computer, to preview changes before committing them, please refer to [`README-DOCUSAURUS.md`](README-DOCUSAURUS.md)

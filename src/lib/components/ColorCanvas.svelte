<script lang="ts">
	const { color }: { color: string } = $props();

	let canvas: HTMLCanvasElement | undefined = $state();
	let helpOpen: boolean = $state(false);
	let helpDialog: HTMLDialogElement | undefined = $state();

	$effect(() => {
		if (helpOpen && helpDialog && !helpDialog.open) {
			helpDialog.showModal();
		}
	});

	const vsSource = `#version 300 es
        in vec2 position;
        out vec2 vUV;
        void main() {
          vUV = position * 0.5 + 0.5;
          gl_Position = vec4(position, 0.0, 1.0);
        }
      `;

	const rgbColor: [number, number, number] = $derived.by(() => {
		const matches = color.match(/\d+(\.\d+)?/g);
		if (!matches || matches.length < 3) return [0, 0, 0];

		const h = parseFloat(matches[0]);
		const s = parseFloat(matches[1]) / 100;
		const l = parseFloat(matches[2]) / 100;

		const k = (n: number) => (n + h / 30) % 12;
		const a = s * Math.min(l, 1 - l);
		const f = (n: number) => l - a * Math.max(-1, Math.min(k(n) - 3, Math.min(9 - k(n), 1)));

		return [Math.round(255 * f(0)), Math.round(255 * f(8)), Math.round(255 * f(4))];
	});

	function linearize(c: number): number {
		if (c <= 0.04045) {
			return c / 12.92;
		} else {
			return Math.pow((c + 0.055) / 1.055, 2.4);
		}
	}

	const baseColor = $derived.by(() => {
		const [r, g, b] = rgbColor;

		return `vec3(${linearize(r / 255)}, ${linearize(g / 255)}, ${linearize(b / 255)})`;
	});

	const fsSource = $derived(`#version 300 es
        precision highp float;
        in vec2 vUV;
        out vec4 fragColor;

        void main() {
          float luminance = mix(1.0, 4.0, vUV.x);

          vec3 hdrColor = ${baseColor} * luminance;

          vec3 sdrColor = clamp(hdrColor, 0.0, 1.0);

          vec3 finalColor = (vUV.y > 0.5) ? hdrColor : sdrColor;

          fragColor = vec4(finalColor, 1.0);
        }
      `);

	function drawColorCanvas(canvas: HTMLCanvasElement | undefined, fsSource: string) {
		if (!canvas) return;

		if ('configureHighDynamicRange' in canvas) {
			canvas.configureHighDynamicRange({ mode: 'extended' });
		}

		const gl = canvas.getContext('webgl2');
		if (!gl) return;

		const floatExt = gl.getExtension('EXT_color_buffer_float');

		/* TODO: Fix typing here */
		if (gl.drawingBufferStorage) {
			gl.drawingBufferStorage(gl.RGBA16F, canvas.width, canvas.height);
		}
		// Tell the browser not to clamp SDR highlights
		if ('drawingBufferToneMapping' in gl) {
			(gl as any).drawingBufferToneMapping = { mode: 'extended' };
		}
		if ('drawingBufferColorSpace' in gl) {
			gl.drawingBufferColorSpace = 'display-p3'; // or 'srgb'
		}

		gl.viewport(0, 0, gl.drawingBufferWidth, gl.drawingBufferHeight);

		function compileShader(source: string, type: number): WebGLShader | null {
			const shader = gl.createShader(type);
			if (!shader) return null;

			gl.shaderSource(shader, source);
			gl.compileShader(shader);

			if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
				console.error('Error compiling shader:', gl.getShaderInfoLog(shader));
				gl.deleteShader(shader);
				return null;
			}

			return shader;
		}

		const program = gl.createProgram();
		gl.attachShader(program, compileShader(vsSource, gl.VERTEX_SHADER)!);
		gl.attachShader(program, compileShader(fsSource, gl.FRAGMENT_SHADER)!);
		gl.linkProgram(program);
		gl.useProgram(program);

		const quadVertices = new Float32Array([-1, -1, 1, -1, -1, 1, -1, 1, 1, -1, 1, 1]);

		const buffer = gl.createBuffer();
		gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
		gl.bufferData(gl.ARRAY_BUFFER, quadVertices, gl.STATIC_DRAW);

		const posAttr = gl.getAttribLocation(program, 'position');
		gl.enableVertexAttribArray(posAttr);
		gl.vertexAttribPointer(posAttr, 2, gl.FLOAT, false, 0, 0);

		gl.drawArrays(gl.TRIANGLES, 0, 6);
	}

	$effect(() => {
		drawColorCanvas(canvas, fsSource);
	});
</script>

<main>
	<canvas bind:this={canvas}></canvas>

	<div class="labels">
		<div class="horizontal-labels">
			<span>sdr</span>
			<span>&harr;</span>
			<span>hdr</span>
		</div>

		<button class="a" onclick={() => (helpOpen = true)}>Can't see it?</button>

		<div class="vertical-labels">
			<span>gradual hdr</span>
			<span>&varr;</span>
			<span>flat sdr</span>
		</div>
	</div>
</main>

{#if helpOpen}
	<dialog bind:this={helpDialog} closedby="any" onclose={() => (helpOpen = false)}>
		<h2>Can't see it?</h2>
		<p>This requires a display & browser that supports HDR.</p>
		<p>Most modern mobile devices do! Try your phone.</p>
		<p>I'd go with Google Chrome: I daily drive Firefox, but it didn't work there.</p>
		<p>And, of course, turn off battery saver and turn up your brightness!</p>
		<button class="a" onclick={() => helpDialog?.close()}>Close</button>
	</dialog>
{/if}

<style>
	main {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		width: calc(100% - 2rem);
		flex-grow: 1;
		padding: 1rem;
		gap: 1rem;
		min-height: 0;
	}

	canvas {
		width: 100%;
		display: block;
		flex-grow: 1;
		min-height: 0;
	}

	.labels {
		display: flex;
		flex-direction: row;
		justify-content: space-between;
		align-items: end;
		width: 100%;
	}

	.vertical-labels {
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		align-items: center;
	}

	button.a {
		background-color: transparent;
		border: none;
		text-decoration: underline;
		cursor: pointer;
	}

	dialog {
		width: 80%;
		max-width: 48rem;
		background-color: rgba(0, 0, 0, 0.85);
		color: inherit;
		border: none;
		border-radius: 0.5rem;
		padding: 1.5rem;

		opacity: 0;
		transform: scale(0.9);

		transition:
			opacity 0.3s ease,
			transform 0.3s ease,
			display 0.3s allow-discrete,
			overlay 0.3s allow-discrete;
	}

	dialog[open] {
		opacity: 1;
		transform: scale(1);
	}

	@starting-style {
		dialog[open] {
			opacity: 0;
			transform: scale(0.9);
		}
	}

	dialog::backdrop {
		background-color: rgba(0, 0, 0, 0);
		transition:
			background-color 0.3s ease,
			display 0.3s allow-discrete,
			overlay 0.3s allow-discrete;
	}

	dialog[open]::backdrop {
		background-color: rgba(0, 0, 0, 0.5);
	}

	@starting-style {
		dialog[open]::backdrop {
			background-color: rgba(0, 0, 0, 0);
		}
	}
</style>

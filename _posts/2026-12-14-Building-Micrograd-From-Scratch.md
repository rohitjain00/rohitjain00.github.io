---
layout: post
comments: true
title: Why Watching Andrej Karpathy Build Micrograd Beats Polished ML Explainers
categories: [Machine Learning, Engineering]
---

If you’ve been around tech for a few years, you probably know the textbook explanation of gradient descent. Picture a blindfolded hiker walking downhill, taking steps proportional to the slope until they reach the bottom of a valley.

I’d read that analogy a dozen times. I could even nod along in meetings when someone mentioned backpropagation or loss functions. But if you’d asked me to sit down and actually implement it without PyTorch holding my hand, I’d have stared at a blank editor.

That changed last weekend when I finally sat through the first lecture of Andrej Karpathy’s [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html)—the [2.5-hour session](https://www.youtube.com/watch?v=VMj-3S1tku0) where he builds [`micrograd`](https://github.com/karpathy/micrograd) from scratch.

<a href="https://www.youtube.com/watch?v=VMj-3S1tku0"><img src="https://img.youtube.com/vi/VMj-3S1tku0/maxresdefault.jpg" alt="Andrej Karpathy - The spelled-out intro to neural networks and backpropagation: building micrograd" style="width: 80%; height: auto; display: block; margin: 1.5rem auto;" /></a>

### The Illusion of Polish

Most modern ML explainers are gorgeous. They have slick motion graphics, 3D-rendered matrices flying across the screen, and tight, ten-minute scripts. You finish watching one and feel like a genius.

Then you try to write code, and that feeling evaporates. **High-production videos often give you the illusion of understanding because they smooth over all the friction.** You’re watching a highlight reel, not the actual work.

Karpathy’s video is the exact opposite:
- An **unedited, 2.5-hour coding session** in a Jupyter notebook.
- **Zero** flashy animations, background music, or jump cuts.
- **Real-time problem solving**—at one point, he literally pauses to Google Wikipedia to double-check a derivative formula.

For a software engineer, watching that is strangely liberating. It strips away the mystique and turns neural networks back into what they actually are: just code, data structures, and a bit of calculus.

### Code-First, Math-Second

What kept me hooked wasn't just the raw format—it was the pacing. Most courses front-load three weeks of linear algebra and multivariable calculus before you ever write a `for` loop. By the time you get to the code, you've already lost the thread.

Karpathy flips that completely. He starts with a simple Python class called `Value` that wraps a single scalar number, writes `__add__` and `__mul__`, builds a tiny expression graph, and **only brings in the math when a specific line of code demands it**.

> **Why this works for engineers:** Because the math is tied directly to a concrete bug or feature you're trying to implement, it actually sticks.

When you need to know how a gradient flows backward through a multiplication node, he draws a quick diagram in the notebook, explains the chain rule in plain English, and immediately writes the `_backward` method. It’s wild how effortlessly he makes complex ideas land without a single fancy edit.

For the first time, I wasn't memorizing what gradient descent *sounded* like. I was watching the gradients accumulate, watching the loss tick down, and seeing what happens underneath the hood.

### The "Aha" Moment

The first two hours are spent entirely in the weeds—building out `Value`, implementing `tanh`, and writing a topological sort so backpropagation runs in the right order. It feels like assembling a bunch of small, weird Lego bricks without seeing the box art.

Then, in the last thirty minutes, Karpathy snaps it all together.

Using the exact `Value` class we just built, he writes:
- **`Neuron`** in about ten lines of Python.
- **`Layer`**, which is just a list of neurons.
- **`MLP`** (multi-layer perceptron), which is just a list of layers.

```python
class Neuron:
    def __init__(self, nin):
        self.w = [Value(np.random.uniform(-1, 1)) for _ in range(nin)]
        self.b = Value(np.random.uniform(-1, 1))

    def parameters(self):
        return self.w + [self.b]

    def __call__(self, x):
        act = sum((wi*xi for wi, xi in zip(self.w, x)), self.b)
        out = act.tanh()
        return out

class Layer:
    def __init__(self, nin, nout):
        self.neurons = [Neuron(nin) for _ in range(nout)]

    def __call__(self, x):
        outs = [n(x) for n in self.neurons]
        return outs[0] if len(outs) == 1 else outs

    def parameters(self):
        return [p for neuron in self.neurons for p in neuron.parameters()]

class MLP:
    def __init__(self, nin, nouts):
        sz = [nin] + nouts
        self.layers = [Layer(sz[i], sz[i+1]) for i in range(len(nouts))]

    def __call__(self, x):
        for layer in self.layers:
            x = layer(x)
        return x

    def parameters(self):
        return [p for layer in self.layers for p in layer.parameters()]
```

<img src="/assets/images/micrograd-architecture.jpg" alt="Micrograd computation graph from Value nodes to Neuron, Layer, and MLP" style="width: 80%; height: auto; display: block; margin: 1.5rem auto;" />

Watching those three classes come together made the entire architecture of modern ML finally click. **There’s no magic black box.** A neural network is just nested loops of scalar multiplications and additions, wrapped in an autograd engine that knows how to nudge weights in the right direction.

If you're a software engineer who has been meaning to learn how this stuff actually works, skip the polished ten-minute explainers. Block off an afternoon, open a blank notebook, and code along with [Karpathy’s `micrograd` lecture](https://www.youtube.com/watch?v=VMj-3S1tku0) (and check out the [`micrograd` repo](https://github.com/karpathy/micrograd) on GitHub). You'll walk away actually understanding the machine, not just the metaphors.

---

*This is the first post in a series documenting my journey learning ML fundamentals from scratch. I'm digging into more of the *Zero to Hero* lectures next and will keep posting what clicks here.*

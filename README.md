# Digit-Recognition-MNIST-ANN
Draw a digit and a neural network trained on MNIST recognises it. A machine-learning side project from the COVID-19 lockdown, with an Angular front end and a Python Flask API.

## Run it

```bash
docker-compose up --build   # front end on http://localhost, API on http://localhost:5000
```

## Online
https://digit-recognition-mnist-ann.netlify.app/

## Description
In this project, I trained an ANN with one hidden layer using backpropagation algorithm on MNIST dataset which later can help our machine to identify a given numeric digit.

## Information
Information and documentation of the dataset can be found on: http://yann.lecun.com/exdb/mnist/

## Technologies
Backend with Python Flask (trying approaching MVC design pattern) <br />
Frontend with Angular 9 <br />
Keras

## ANN model
With 3 layers, 2 with 64 neurons and activation function = relu and  1 layer with 10 neurons with activation function= softmax

## Examples

1.
![Example 1](images/screenshot1.png)
2.
![Example 2](images/screenshot2.png)
3.
![Example 3](images/screenshot3.png)

## License

MIT

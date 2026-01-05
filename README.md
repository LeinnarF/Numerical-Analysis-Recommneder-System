# Recommender System using Matrix Factorization

This project implements a recommender system using two matrix factorization techniques: Stochastic Gradient Descent (SGD) and Alternating Least Squares (ALS). The system is designed to predict user ratings for movies based on historical data.

## Features

- **Data Loading**: Loads user-item ratings and movie titles from the MovieLens dataset.
- **Matrix Factorization**: Implements two methods for collaborative filtering:
    - **SGD**: Uses stochastic gradient descent to optimize user and item latent feature matrices.
    - **ALS**: Utilizes alternating least squares to solve for user and item factors iteratively.
- **Sparsity Calculation**: Computes the sparsity of the user-item rating matrix.
- **Model Training**: Trains the models and tracks the root mean square error (RMSE) for convergence analysis.
- **Movie Recommendations**: Generates movie recommendations for users based on predicted ratings.

## Usage

1. Ensure required libraries are installed (e.g., pandas, numpy, matplotlib).
2. Load the dataset and create the user-item rating matrix.
3. Train the models using either SGD or ALS.
4. Use the trained models to recommend movies to users.

## Visualization

- Plots the convergence of RMSE for both SGD and ALS methods to compare performance.

## Example

The system provides a function to recommend top N movies for a given user based on the trained model.

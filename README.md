# Loan App

A FastAPI-based application for loan prediction using a machine learning model.

## Overview

This application provides a REST API endpoint for predicting loan outcomes based on input features. It uses a pre-trained machine learning model and a scaler for feature normalization.

## Project Structure

- `main.py` - FastAPI application with prediction endpoint
- `model.pkl` - Pre-trained machine learning model
- `Scaler.pkl` - Fitted scaler for feature normalization
- `loan_data.csv` - Training data
- `loan.ipynb` - Jupyter notebook for model development
- `Untitled.ipynb` - Additional notebook

## Installation

Install the required dependencies:

```bash
pip install fastapi uvicorn joblib numpy pydantic
```

## Usage

Start the server:

```bash
python main.py
```

The API will be available at `http://127.0.0.1:8000`

## API Endpoints

### POST /predict/

Predicts loan outcome based on input features.

**Request Body:**
```json
{
  "x1": 0.5,
  "x2": 0.3,
  "x3": 0.7,
  "x4": 0.2,
  "x5": 0.6
}
```

**Response:**
```json
{
  "prediction": 0
}
```

**Parameters:**
- `x1` (float): Feature 1
- `x2` (float): Feature 2
- `x3` (float): Feature 3
- `x4` (float): Feature 4
- `x5` (float): Feature 5

## Model Information

The model uses 5 input features and produces binary classification predictions (0 or 1).

All input features are normalized using the pre-fitted scaler before making predictions.

## Interactive Documentation

Once the server is running, access the interactive API documentation at:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`


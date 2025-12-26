# SpinToWin

A React application where users can submit reviews and spin a roulette wheel for a chance to win prizes.

## How to Run Locally

1.  **Install dependencies:**
    ```bash
    npm install
    ```

2.  **Start the development server:**
    ```bash
    npm run dev
    ```

3.  **Open the application:**
    Open your browser and navigate to `http://localhost:8080` (or the port shown in your terminal).

## User Flow

The application follows a sequential flow designed to encourage user feedback:

1.  **Authentication:**
    *   Users start at the landing page and proceed to the **Auth** page.
    *   New users must **Sign Up**, while existing users can **Login**.

2.  **Submit a Review:**
    *   After authentication, users are directed to the **Review** page.
    *   Users must submit a review (minimum 10 characters) to proceed.
    *   *Note: If a user has already reviewed, they are automatically redirected to the Roulette page.*

3.  **Spin the Wheel:**
    *   Upon submitting a valid review, users unlock the **Roulette** page.
    *   Users can spin the wheel to win or lose.
    *   After the result, users can choose to "Try Again," which resets their status and allows them to submit another review for another spin.

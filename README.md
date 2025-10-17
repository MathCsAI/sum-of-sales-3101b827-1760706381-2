# Product Sales Dashboard

This is a single-page web application (SPA) designed to display an overview of product sales. It uses vanilla HTML, CSS, and JavaScript, leveraging the Bootstrap framework for a clean, responsive, and professional user interface. All data processing and rendering occur client-side, making it a lightweight solution without the need for a backend server.

## Features

*   **Product Sales Table:** Displays a list of products with their individual total sales figures.
*   **Dynamic Total Sales:** Automatically calculates and updates the grand total sales amount based on the products listed.
*   **Responsive Design:** Optimized for various screen sizes, from mobile devices to desktops, thanks to Bootstrap.
*   **Client-Side Logic:** All data handling and UI updates are managed entirely in the browser using JavaScript.
*   **Vanilla Stack:** Built with pure HTML, CSS, and JavaScript, ensuring high performance and easy understanding.

## Technologies Used

*   **HTML5:** For the core structure and content.
*   **CSS3:** For styling, including custom styles and overrides.
*   **JavaScript (ES6+):** For all interactive and dynamic functionalities.
*   **Bootstrap 5.3:** A popular CSS framework used for responsive design, pre-styled components (like tables), and overall professional look and feel. Loaded via CDN.

## Setup and Usage

This application is a single-page web app and does not require any build tools or a specific server setup.

1.  **Clone the repository (or save the files):**
    If you have the files, simply ensure `index.html`, `README.md`, and `LICENSE` are in the same directory.

2.  **Open `index.html`:**
    Navigate to the directory where you saved the files and open `index.html` in your web browser. That's it! The application will load and display the product sales data.

## Code Structure

*   **`index.html`**: Contains the full HTML structure, embedded CSS styles, and all JavaScript logic.
    *   Bootstrap CSS and JS are loaded via CDN links in the `<head>` and at the end of `<body>` respectively.
    *   The `#product-sales` table displays individual product sales.
    *   The `#total-sales` element in the table's `<tfoot>` shows the aggregated sales.
    *   The embedded JavaScript handles:
        *   Defining sample `products` data.
        *   `renderProductSalesTable()`: Populates the `tbody` of the `#product-sales` table.
        *   `updateTotalSales()`: Calculates and updates the `textContent` of the `#total-sales` element.
        *   An event listener `DOMContentLoaded` ensures that the functions run only after the entire HTML is loaded.

## Error Handling and Loading States

*   **Error Handling (JavaScript):** Basic checks are implemented within JavaScript functions (`renderProductSalesTable`, `updateTotalSales`) to log errors to the console if critical DOM elements (like `#product-sales tbody` or `#total-sales`) are not found. This helps in debugging and ensures the script doesn't crash if the HTML structure is unexpectedly altered.
*   **Loading States:** For this simple application, explicit loading states (spinners, skeleton loaders) are not strictly necessary as data is immediately available client-side. The `DOMContentLoaded` event ensures that the UI is rendered only when the HTML is fully parsed, preventing flash of unstyled content or interaction with non-existent elements.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.
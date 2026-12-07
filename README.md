# Portfolio 

## Preview
![Portfolio](https://github.com/user-attachments/assets/1de8c197-4d40-4de6-9a60-f75ff1cc7c7f)

## GitHub Pages deployment

The Pages workflow builds and deploys the site whenever `master` is pushed, or when it is run manually from the Actions tab.

1. In the repository's **Settings → Pages**, select **GitHub Actions** as the build and deployment source.
2. For the contact form, add the following under **Settings → Secrets and variables → Actions → Repository secrets**, using the values from your local `.env` file: `REACT_APP_SERVICE_ID`, `REACT_APP_TEMPLATE_ID`, and `REACT_APP_PUBLIC_KEY`. These values are embedded in the public website; do not use private credentials.
3. Push the workflow to `master` and check the **Actions** tab for the deployment. Without a custom domain, the expected URL is https://etan31.github.io/Portfolio_using_react/.

The contact form requires valid EmailJS configuration; the rest of the portfolio can be deployed without it.


## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

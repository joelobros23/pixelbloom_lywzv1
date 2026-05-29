# PixelBloom - FTNBH8X

<p align="center">
  <img src="https://raw.githubusercontent.com/ruby/logo/master/ruby_logo_medium.png" alt="Ruby Logo" width="100"/>
  <img src="https://raw.githubusercontent.com/rails/rails/main/activestorage/app/assets/images/rails.png" alt="Rails Logo" width="100"/>
</p>

## Cultivating Digital Art, One Pixel at a Time.

**FTNBH8X**: *Future Technologies, New Bloom, High-Resolution Experiences, 8th Iteration.*

PixelBloom is an immersive digital art marketplace and community platform, meticulously crafted to empower digital artists, photographers, and creators worldwide. It serves as a vibrant ecosystem where artistic talent flourishes, discoverability thrives, and genuine connections are forged between creators and collectors. Born out of a passion for high-quality digital assets and a belief in fair compensation for artists, PixelBloom aims to redefine the online art gallery experience.

---

## 🚀 About The Project

In an increasingly digital world, the need for a dedicated, robust, and artist-centric platform for showcasing and monetizing digital art has never been more apparent. Existing solutions often fall short, plagued by exorbitant fees, clunky user interfaces, limited discovery tools, or a lack of genuine community features. PixelBloom - FTNBH8X was conceived to address these very challenges.

We envision a world where every pixel tells a story, and every artist finds their audience. PixelBloom is more than just a marketplace; it's a sanctuary for digital creativity, a launchpad for emerging talents, and a curated gallery for seasoned professionals. Our core philosophy revolves around empowering creators, fostering a supportive community, and providing a seamless, secure, and aesthetically pleasing experience for both artists and collectors.

### Problem Solved:
*   **Limited Discoverability:** Many talented digital artists struggle to gain visibility amidst crowded general-purpose platforms. PixelBloom offers specialized curation and discovery tools.
*   **Unfair Monetization:** High platform fees and complex payout structures often reduce artists' earnings. We aim for transparent, artist-friendly commission rates.
*   **Lack of Community:** Generic platforms often lack the specialized community features necessary for artists to connect, collaborate, and grow. PixelBloom emphasizes social interaction and feedback.
*   **Subpar User Experience:** Cluttered interfaces, poor asset management, and unreliable performance detract from the art itself. We prioritize clean design and robust performance.

### Target Audience:
*   **Digital Artists & Illustrators:** Looking for a platform to showcase portfolios, sell prints/licenses, and connect with peers and patrons.
*   **Photographers:** Seeking a dedicated space for selling high-resolution digital photographs and art prints.
*   **Graphic Designers & Animators:** Interested in selling stock assets, custom design services, or unique digital creations.
*   **Art Collectors & Enthusiasts:** Actively seeking unique, high-quality digital art, illustrations, and photography from a curated selection of artists.
*   **Creative Agencies & Businesses:** Looking to license digital assets for commercial projects directly from creators.

### Why "FTNBH8X"?
The seemingly enigmatic "FTNBH8X" is an internal identifier that evolved into an acronym embodying our ambitious vision: **F**uture **T**echnologies, **N**ew **B**loom, **H**igh-Resolution **E**xperiences, **8**th Iteration. It signifies our commitment to leveraging cutting-edge web technologies, fostering a new era of digital artistic expression, ensuring unparalleled visual quality, and representing the project's refined evolution through multiple design and development sprints.

---

## ✨ Key Features

PixelBloom - FTNBH8X is packed with a comprehensive suite of features designed to cater to the diverse needs of its user base.

### 🎨 For Artists:

*   **Intuitive Artwork Management:**
    *   **Drag-and-Drop Uploader:** Effortlessly upload single or multiple digital artworks.
    *   **Rich Metadata Editor:** Add comprehensive details including titles, descriptions, categories, tags, color palettes, and mood keywords.
    *   **Multi-Format Support:** Seamlessly handles JPG, PNG, GIF, SVG, WebP, and potentially even short MP4/WEBM clips for animations.
    *   **Smart Watermarking:** Automatic, customizable watermarking applied to preview images to protect intellectual property.
    *   **Licensing & Pricing Options:** Define commercial and personal use licenses, set fixed prices, or enable print-on-demand options (integration with third-party services like Printful/Gelato planned).
    *   **Version Control:** Manage different versions of an artwork for updates or limited editions.
    *   **Draft & Publish Workflow:** Prepare artworks in draft mode before publishing them to the public gallery.
*   **Comprehensive Artist Profiles:**
    *   Showcase full portfolio, bio, social media links, and artist statements.
    *   Display follower count, sales history, and average ratings.
    *   Customizable gallery layouts to best present their work.
*   **Sales & Analytics Dashboard:**
    *   Track sales, revenue, and popular artworks.
    *   View detailed insights on artwork performance, views, and favorites.
    *   Manage customer orders and download requests.
*   **Secure Payouts:** Integrate with leading payment processors (e.g., Stripe Connect) for reliable and timely artist payouts with clear fee structures.

### 🔭 For Collectors & Enthusiasts:

*   **Powerful Discovery Engine:**
    *   **Advanced Search & Filtering:** Filter artworks by category, tags, keywords, color dominance, artist, price range, orientation, resolution, and more.
    *   **Curated Collections:** Explore editor's picks, themed collections, and seasonal showcases.
    *   **Trending & New Arrivals:** Discover the latest and most popular artworks on the platform.
    *   **Artist Spotlights:** Featured artists and in-depth interviews to learn about their creative process.
*   **Seamless E-commerce Experience:**
    *   **Secure Shopping Cart:** Add multiple artworks to a cart for a single, streamlined checkout.
    *   **Multiple Payment Options:** Support for major credit cards, PayPal, and other local payment methods.
    *   **Instant Downloads:** Access purchased digital assets immediately after successful payment.
    *   **Order History:** Easily view and re-download past purchases.
*   **Personalized Experience:**
    *   **Follow Artists:** Stay updated with new releases from favorite creators.
    *   **Favorites & Wishlists:** Curate personal collections of beloved artworks.
    *   **Recommendation Engine:** Intelligent suggestions based on browsing history and preferences (future iteration).

### 🤝 Community & Social Interaction:

*   **Follow System:** Build a network by following favorite artists and collectors.
*   **Commenting & Reviews:** Engage with artworks through comments and provide feedback/reviews on purchases.
*   **Private Messaging:** Direct communication between artists and collectors for inquiries or commissions.
*   **Activity Feed:** A personalized feed showing updates from followed artists and community interactions.
*   **Community Forums/Groups (Planned):** Dedicated spaces for discussions, critiques, and collaborations.

### ⚙️ Under The Hood (Technical Features):

*   **Robust Authentication & Authorization:** Implemented with `Devise` for secure user management, including email confirmation, password reset, and role-based access control (Artist/Collector/Admin).
*   **Cloud-Based Asset Storage:** Utilizes AWS S3 (via `Active Storage`) for highly available, scalable, and secure storage of original and processed artwork files.
*   **Optimized Image Processing:** `ImageMagick` (via `ImageProcessing` gem) handles on-the-fly resizing, format conversion, watermarking, and thumbnail generation for optimal delivery.
*   **Performance-Oriented Architecture:**
    *   Extensive use of caching (fragment caching, Redis for data caching, potentially Cloudflare for CDN).
    *   Database indexing and optimized queries (`PostgreSQL`).
    *   Asynchronous job processing (`Sidekiq` or `GoodJob`) for background tasks like image processing, email notifications, and data analytics.
*   **Security First:**
    *   Protection against common web vulnerabilities (CSRF, XSS, SQL Injection).
    *   Regular security audits and dependency updates.
    *   Strict input validation and sanitization.
*   **Admin Dashboard:** A comprehensive administrative interface (e.g., `ActiveAdmin` or custom built) for user management, content moderation, sales reporting, and platform configuration.
*   **API Endpoints (Future):** Planned GraphQL or RESTful API for external integrations and mobile applications.
*   **Responsive & Modern UI:** Built with `Tailwind CSS` for a highly customizable, mobile-first design system ensuring a consistent and beautiful experience across all devices.

---

## 🛠️ Technologies Used

PixelBloom - FTNBH8X is built on a modern, robust, and scalable technology stack, predominantly leveraging the power of Ruby on Rails.

*   **Backend Framework:** Ruby on Rails 7.x
*   **Programming Language:** Ruby 3.x
*   **Database:** PostgreSQL
*   **Frontend Styling:** Tailwind CSS
*   **JavaScript Framework:** Stimulus.js (part of Rails Hotwire)
*   **Asset Management:** Node.js & Yarn
*   **Authentication:** Devise
*   **File Uploads & Storage:** Active Storage with AWS S3
*   **Image Processing:** ImageMagick via `image_processing` gem
*   **Background Jobs:** Sidekiq (for asynchronous tasks like email delivery, image processing, etc.)
*   **Testing Frameworks:** RSpec, FactoryBot, Faker, Capybara
*   **Payment Gateway:** Stripe (via `stripe-ruby` gem, potentially Stripe Connect for artist payouts)
*   **Environment Variables:** Dotenv-Rails
*   **Code Quality:** RuboCop

---

## 🚀 Installation

Follow these instructions to set up PixelBloom - FTNBH8X on your local development machine.

### Prerequisites

Ensure you have the following installed on your system:

*   **Ruby:** `~> 3.2.2` (use `rbenv` or `RVM` for version management)
*   **Rails:** `~> 7.0.8`
*   **PostgreSQL:** `~> 14.x` (or later)
*   **Node.js:** `~> 18.x` (LTS recommended)
*   **Yarn:** `~> 1.x` (or npm `~> 9.x`)
*   **ImageMagick:** `~> 7.x` (required for Active Storage image processing)
    *   *macOS:* `brew install imagemagick`
    *   *Ubuntu/Debian:* `sudo apt-get install imagemagick libmagickwand-dev`
*   **Git:** For cloning the repository.

### Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/pixelbloom-ftnbh8x.git
    cd pixelbloom-ftnbh8x
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    PixelBloom uses PostgreSQL.
    *   Create the database:
        ```bash
        rails db:create
        ```
    *   Run migrations:
        ```bash
        rails db:migrate
        ```
    *   (Optional) Seed the database with initial data (e.g., admin user, categories, sample artworks):
        ```bash
        rails db:seed
        ```

5.  **Environment Variables:**
    The project relies on environment variables for sensitive information (API keys, database credentials, etc.).
    *   Create a `.env` file in the root directory of the project:
        ```bash
        cp .env.sample .env
        ```
    *   Open `.env` and fill in the required values. At a minimum, you'll need:
        ```
        SECRET_KEY_BASE=your_super_long_and_secret_rails_key # Generate with `rails secret`
        RAILS_MASTER_KEY=your_rails_master_key # From config/credentials.yml.enc, for development it's often not strictly needed unless decrypting credentials directly in .env is chosen.
        DATABASE_URL=postgres://localhost:5432/pixelbloom_development
        AWS_ACCESS_KEY_ID=your_aws_access_key_id
        AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
        AWS_REGION=your_aws_region # e.g., us-east-1
        AWS_BUCKET_NAME=your_pixelbloom_s3_bucket_name
        STRIPE_PUBLIC_KEY=pk_test_...
        STRIPE_SECRET_KEY=sk_test_...
        ```
    *   *Note on `RAILS_MASTER_KEY`:* For local development, if you don't want to use AWS S3 immediately, you can configure Active Storage to use `disk` storage in `config/environments/development.rb`. If you *do* use `credentials.yml.enc` for some secrets, ensure `RAILS_MASTER_KEY` is set correctly. The `.env` approach is generally simpler for quick local setup.

6.  **Start the Rails Server:**
    ```bash
    rails s
    ```
    The application should now be accessible at `http://localhost:3000`.

7.  **Run Background Jobs (Sidekiq - Optional but Recommended):**
    If you have Sidekiq installed and configured:
    ```bash
    bundle exec sidekiq
    ```
    This will process background tasks like image transformations, emails, etc.

### Running Tests

To ensure everything is working correctly and to verify changes before contributing:

```bash
bundle exec rspec # If using RSpec
# or
rails test # If using Rails default Minitest
```

### Dockerized Development (Optional)

For a more isolated and consistent development environment, you can use Docker and Docker Compose.

1.  **Install Docker Desktop:** Make sure Docker Desktop is installed and running on your system.
2.  **Build Images:**
    ```bash
    docker-compose build
    ```
3.  **Setup Database (first time):**
    ```bash
    docker-compose run web rails db:create
    docker-compose run web rails db:migrate
    docker-compose run web rails db:seed # If you have seed data
    ```
4.  **Start Services:**
    ```bash
    docker-compose up
    ```
    The application will be available at `http://localhost:3000` (or the port mapped in `docker-compose.yml`).
5.  **Accessing the Rails Console within Docker:**
    ```bash
    docker-compose run web rails console
    ```
6.  **Running Tests within Docker:**
    ```bash
    docker-compose run web bundle exec rspec
    ```

---

## 🤝 Contributing

We welcome contributions from the community! Whether it's reporting bugs, suggesting new features, improving documentation, or submitting code, your help is invaluable in making PixelBloom - FTNBH8X the best platform for digital artists.

Please read our `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` (to be created) for detailed guidelines.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `pixelbloom-ftnbh8x` repository to your GitHub account.
2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/YOUR_GITHUB_USERNAME/pixelbloom-ftnbh8x.git
    cd pixelbloom-ftnbh8x
    ```
3.  **Create a New Branch:** Choose a descriptive name for your branch, e.g., `feature/add-dark-mode` or `bugfix/payment-error`.
    ```bash
    git checkout -b feature/your-feature-name
    ```
4.  **Make Your Changes:** Implement your feature, fix the bug, or improve documentation.
    *   **Follow Ruby on Rails Conventions:** Adhere to standard Rails practices and design patterns.
    *   **Write Tests:** New features and bug fixes should ideally be accompanied by appropriate tests (unit, integration, feature tests using RSpec/Capybara).
    *   **Lint Your Code:** Ensure your code adheres to our style guidelines using `RuboCop`.
        ```bash
        bundle exec rubocop -a
        ```
    *   **Update Documentation:** If your changes affect the functionality or setup, update the README or relevant documentation files.
5.  **Commit Your Changes:** Write clear, concise commit messages.
    ```bash
    git commit -m "Feat: Add [brief description of your feature/fix]"
    ```
    Or for more detailed commits:
    ```bash
    git commit # This will open your default editor for a multi-line message
    ```
6.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-feature-name
    ```
7.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub.
    *   Click on the "Compare & pull request" button.
    *   Provide a detailed description of your changes, why they are needed, and how they were tested. Include screenshots or GIFs if applicable.
    *   Reference any related issues (e.g., `Closes #123`).
    *   Submit the Pull Request.

### Development Guidelines

*   **Code Style:** We enforce a consistent code style using `RuboCop`. Please run `bundle exec rubocop -a` before committing.
*   **Testing:** All new features or bug fixes should be covered by tests. We aim for high test coverage to ensure stability and prevent regressions.
*   **Feedback:** Be open to feedback during the PR review process. We believe in constructive criticism to improve the quality of the codebase.
*   **Issues:** Before starting on a new feature or bug fix, check the [Issues](https://github.com/your-username/pixelbloom-ftnbh8x/issues) section to see if it's already being worked on or if there's an existing discussion. If not, consider opening an issue first to discuss your proposed changes.

### Code of Conduct

We are committed to fostering an open and welcoming environment. Please review our `CODE_OF_CONDUCT.md` (to be created) for expectations regarding respectful and inclusive behavior.

---

## 🗺️ Roadmap

PixelBloom - FTNBH8X is under active development. Here's a glimpse of what's planned for the future:

*   **V2.0 Core Enhancements (Current Focus):**
    *   Refined search algorithms and personalized recommendations.
    *   Multi-language support for global accessibility.
    *   Enhanced performance optimizations (e.g., GraphQL API for specific frontend needs).
    *   Comprehensive admin dashboard for content moderation and platform analytics.
*   **Social & Community Expansion:**
    *   Dedicated artist forums and groups for discussions and collaborations.
    *   Live streaming features for artists to showcase their process.
    *   Badges and achievement system for gamification and recognition.
*   **Advanced Monetization Options:**
    *   Subscription tiers for exclusive artist content.
    *   Auction capabilities for unique or limited-edition digital art.
    *   Integration with print-on-demand services for physical art products.
*   **Mobile Applications:** Native iOS and Android apps for an even more seamless experience.
*   **Blockchain Integration (Exploratory):** Investigating potential for NFT (Non-Fungible Token) creation and sales for digital authenticity and ownership.

---

## 👤 Team & Maintainers

PixelBloom - FTNBH8X is primarily maintained by a dedicated team of passionate developers.

*   **Lead Developer:** [Your Name/Team Lead Name] - [@YourGithubHandle](https://github.com/YourGithubHandle)
*   **Core Contributors:** (List core contributors if applicable)

We are always looking for more contributors to help us grow and improve the platform!

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

We extend our gratitude to the following projects, communities, and individuals that have inspired and supported the development of PixelBloom - FTNBH8X:

*   The Ruby on Rails Core Team and the entire Ruby community.
*   The creators and maintainers of all the open-source gems and libraries we utilize.
*   Tailwind CSS for making beautiful UI development a joy.
*   The vibrant digital art communities on platforms like DeviantArt, ArtStation, and Behance for inspiring our vision.

---

## 📞 Contact

Have questions, suggestions, or just want to say hello?

*   **Project Link:** `https://github.com/your-username/pixelbloom-ftnbh8x`
*   **Email:** `support@pixelbloom.com` (Fictional)
*   **Twitter:** `@PixelBloomArt` (Fictional)

Thank you for your interest in PixelBloom - FTNBH8X! We hope you enjoy cultivating and discovering digital art with us.
# Work Day Scheduler

A simple calendar application for saving tasks for each hour of a standard work day. Time blocks are color coded so you can see at a glance what is in the past, what is happening now and what is coming up.

This is the Third-Party APIs Challenge from a coding boot camp. The page runs in the browser, and its content is updated dynamically with jQuery.

## Live Demo

[View the deployed app](https://jveyhl.github.io/work_day_scheduler/)

## Screenshots

![The top of the Work Day Scheduler, showing the current date and time and hourly time blocks starting at 8 AM, each with a task and a save button](assets/images/app_top.png)

![The bottom of the Work Day Scheduler, showing the later time blocks and the Clear Schedule button](assets/images/app_bottom.png)

## Features

- **The current date and time** are shown at the top of the page.
- **Twelve hourly time blocks**, from 8 AM to 7 PM.
- **Color coding:** blocks are grey for past hours, red for the current hour and green for future hours.
- **Save tasks** by typing in a block and clicking its save icon. Tasks are stored in your browser's `localStorage`, so they are still there after you refresh the page.
- **Clear Schedule** button to erase all saved tasks.

## Built With

- HTML, CSS and JavaScript
- [jQuery](https://jquery.com/) for building the time blocks and handling events
- [Day.js](https://day.js.org/) for dates and times
- [Bootstrap 5](https://getbootstrap.com/) for layout
- [Font Awesome](https://fontawesome.com/) for the save icon
- [Google Fonts](https://fonts.google.com/) (Fira Sans)

## How to Use

1. Look at the color of each time block: grey is in the past, red is the current hour and green is still to come.
2. Click a time block and enter a task.
3. Click the save icon next to the block to save the task.
4. Click **Clear Schedule** to erase all tasks.

## Run It Locally

No installation is needed. Clone the repository and open `index.html` in a browser, with an internet connection for the libraries.

```bash
git clone https://github.com/jveyhl/work_day_scheduler.git
```

## Project Structure

```
work_day_scheduler/
├── assets/
│   ├── css/style.css
│   ├── images/           Screenshots used in this README
│   └── js/script.js      Builds the time blocks, colors them and saves tasks
└── index.html
```

## Credits

Starter code and guidance provided by the boot camp. Thanks to George (Georgeyoo), Matt Fyke and Courtney Mathena.

## License

Released under the MIT License. See the [LICENSE](LICENSE) file for details.

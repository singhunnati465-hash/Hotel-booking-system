# Hotel booking system

A Python project exploring how to prevent double bookings and report hotel revenue. [View the notebook](hotel_bookings.ipynb).

![Booking outcomes for a synthetic sample](bookings.png)

## How it works

The booking system checks new stays against active reservations for the same room. A guest can arrive on the previous guest’s checkout date. Cancelled reservations no longer block a room.

The notebook uses NumPy and Matplotlib to summarise room demand, cancellations and revenue. Revenue includes only checked-out stays and uses the nightly rate multiplied by nights stayed.

## Run locally

Download the files into one folder. From that folder run

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `hotel_bookings.ipynb` and run the cells in order.

## Scope

The 100 synthetic reservations cover 24 rooms across three fictional hotels. The results illustrate the code and do not describe real hotel performance. Changes made in the notebook stay in memory until the session ends or the data is reloaded.

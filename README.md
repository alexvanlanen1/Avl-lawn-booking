export default function LawnMowingBookingApp() { const { useState } = React;

const today = new Date(); const currentMonth = today.getMonth(); const currentYear = today.getFullYear();

const [selectedDate, setSelectedDate] = useState(null); const [bookings, setBookings] = useState({}); const [formData, setFormData] = useState({ name: "", address: "", });

const daysInMonth = new Date(currentYear, currentMonth + 1, 0).getDate();

const formatDateKey = (day) => { return ${currentYear}-${currentMonth + 1}-${day}; };

const handleBooking = () => { if (!selectedDate) { alert("Please select a day."); return; }

if (!formData.name || !formData.address) {
  alert("Please fill out your name and address.");
  return;
}

const dateKey = formatDateKey(selectedDate);
const currentBookings = bookings[dateKey] || [];

if (currentBookings.length >= 4) {
  alert("This day is fully booked.");
  return;
}

const updatedBookings = {
  ...bookings,
  [dateKey]: [
    ...currentBookings,
    {
      name: formData.name,
      address: formData.address,
    },
  ],
};

setBookings(updatedBookings);
setFormData({ name: "", address: "" });

alert("Your lawn mowing request has been submitted!");

};

const monthName = today.toLocaleString("default", { month: "long" });

return ( <div className="min-h-screen bg-green-50 p-6 font-sans"> <div className="max-w-6xl mx-auto"> <div className="text-center mb-8"> <h1 className="text-5xl font-bold text-green-800 mb-2"> AVL Lawn Mowing Schedule </h1> <p className="text-lg text-gray-700"> Book your lawn mowing date online. </p> </div>

<div className="grid lg:grid-cols-3 gap-6">
      <div className="lg:col-span-2 bg-white rounded-3xl shadow-xl p-6">
        <div className="flex items-center justify-between mb-6">
          <h2 className="text-3xl font-semibold text-green-700">
            {monthName} {currentYear}
          </h2>
          <div className="text-sm text-gray-500">
            Max 4 bookings per day
          </div>
        </div>

        <div className="grid grid-cols-7 gap-3 mb-4 text-center font-semibold text-gray-700">
          <div>Sun</div>
          <div>Mon</div>
          <div>Tue</div>
          <div>Wed</div>
          <div>Thu</div>
          <div>Fri</div>
          <div>Sat</div>
        </div>

        <div className="grid grid-cols-7 gap-3">
          {Array.from({ length: daysInMonth }, (_, i) => {
            const day = i + 1;
            const dateKey = formatDateKey(day);
            const bookingCount = (bookings[dateKey] || []).length;
            const isFull = bookingCount >= 4;
            const isSelected = selectedDate === day;

            return (
              <button
                key={day}
                onClick={() => setSelectedDate(day)}
                className={`rounded-2xl p-4 h-24 border-2 transition-all duration-200 text-left ${
                  isSelected
                    ? "border-green-700 bg-green-100"
                    : "border-gray-200 bg-white hover:border-green-500"
                } ${isFull ? "opacity-60" : ""}`}
              >
                <div className="font-bold text-lg text-gray-800">{day}</div>
                <div className="mt-2 text-sm">
                  {bookingCount}/4 booked
                </div>
                {isFull && (
                  <div className="text-xs text-red-600 mt-1 font-semibold">
                    FULL
                  </div>
                )}
              </button>
            );
          })}
        </div>
      </div>

      <div className="bg-white rounded-3xl shadow-xl p-6 h-fit">
        <h2 className="text-3xl font-semibold text-green-700 mb-6">
          Request Service
        </h2>

        <div className="space-y-5">
          <div>
            <label className="block text-sm font-medium text-gray-700 mb-2">
              Selected Date
            </label>
            <div className="w-full border rounded-2xl p-4 bg-gray-50 text-gray-800">
              {selectedDate
                ? `${monthName} ${selectedDate}, ${currentYear}`
                : "No date selected"}
            </div>
          </div>

          <div>
            <label className="block text-sm font-medium text-gray-700 mb-2">
              Full Name
            </label>
            <input
              type="text"
              value={formData.name}
              onChange={(e) =>
                setFormData({ ...formData, name: e.target.value })
              }
              placeholder="Enter your name"
              className="w-full border rounded-2xl p-4 focus:outline-none focus:ring-2 focus:ring-green-600"
            />
          </div>

          <div>
            <label className="block text-sm font-medium text-gray-700 mb-2">
              Address
            </label>
            <textarea
              value={formData.address}
              onChange={(e) =>
                setFormData({ ...formData, address: e.target.value })
              }
              placeholder="Enter your address"
              rows={4}
              className="w-full border rounded-2xl p-4 focus:outline-none focus:ring-2 focus:ring-green-600"
            />
          </div>

          <button
            onClick={handleBooking}
            className="w-full bg-green-700 hover:bg-green-800 text-white font-bold py-4 rounded-2xl transition-all duration-200 shadow-lg"
          >
            Submit Booking Request
          </button>
        </div>

        {selectedDate && (
          <div className="mt-8">
            <h3 className="text-xl font-semibold text-gray-800 mb-3">
              Current Bookings
            </h3>

            {(bookings[formatDateKey(selectedDate)] || []).length === 0 ? (
              <div className="text-gray-500">No bookings yet.</div>
            ) : (
              <div className="space-y-3">
                {(bookings[formatDateKey(selectedDate)] || []).map(
                  (booking, index) => (
                    <div
                      key={index}
                      className="border rounded-2xl p-3 bg-gray-50"
                    >
                      <div className="font-semibold text-gray-800">
                        {booking.name}
                      </div>
                      <div className="text-sm text-gray-600">
                        {booking.address}
                      </div>
                    </div>
                  )
                )}
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  </div>
</div>

); }

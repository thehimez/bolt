import React, { useState } from 'react';
import {
  MapPin, Zap, User, Briefcase, Shield, Clock, TrendingUp,
  Menu, X, ChevronRight, Calculator, AlertTriangle, Building2,
  GraduationCap, Palmtree
} from 'lucide-react';

/* ----------------------------------------------------
   DATA CONFIGURATION — CITY DATA + SUBSCRIPTIONS
---------------------------------------------------- */

const CITIES = {
  INDORE: {
    name: 'Indore',
    type: 'price_sensitive',
    baseRate: 4,
    unlock: 10,
    studentLite: 449,
    commuter: 899,
    description: "Strong student population, high price sensitivity.",
    icon: <GraduationCap className="w-5 h-5 text-indigo-500" />
  },
  JAIPUR: {
    name: 'Jaipur',
    type: 'tourist',
    baseRate: 4,
    unlock: 10,
    studentLite: 499,
    commuter: 949,
    description: "Tourism-heavy city with strong casual-use traffic.",
    icon: <Palmtree className="w-5 h-5 text-orange-500" />
  },
  PUNE: {
    name: 'Pune',
    type: 'tech_savvy',
    baseRate: 5,
    unlock: 10,
    studentLite: 549,
    commuter: 999,
    description: "Large student & IT crowd, early adopters.",
    icon: <Briefcase className="w-5 h-5 text-blue-500" />
  },
  BENGALURU: {
    name: 'Bengaluru',
    type: 'premium',
    baseRate: 5,
    unlock: 15,
    studentLite: 599,
    commuter: 1099,
    description: "High office-hour demand, traffic-heavy city.",
    icon: <Building2 className="w-5 h-5 text-purple-500" />
  }
};

const SUBSCRIPTIONS = [
  {
    id: 'student',
    title: 'Student Lite',
    icon: <User className="w-6 h-6" />,
    desc: '60 mins/day • Mon–Sat',
    color: 'bg-yellow-100 text-yellow-800'
  },
  {
    id: 'commuter',
    title: 'Commuter Pass',
    icon: <Briefcase className="w-6 h-6" />,
    desc: '120 mins/day • Priority Support',
    color: 'bg-blue-100 text-blue-800',
    popular: true
  },
  {
    id: 'tourist',
    title: 'Tourist Flex',
    icon: <MapPin className="w-6 h-6" />,
    desc: '45 mins/day • Any City',
    color: 'bg-green-100 text-green-800',
    fixedPrice: 299
  }
];

/* ----------------------------------------------------
   HEADER COMPONENT
---------------------------------------------------- */

const Header = ({ selectedCity, setSelectedCity, showMobileMenu, setShowMobileMenu }) => (
  <nav className="bg-slate-900 text-white sticky top-0 z-50 shadow-lg">
    <div className="max-w-7xl mx-auto px-4 flex justify-between items-center h-16">
      <div className="flex items-center space-x-2">
        <Zap className="w-8 h-8 text-yellow-400" />
        <span className="text-2xl font-bold">BOLT<span className="text-yellow-400">.</span></span>
      </div>

      <div className="hidden md:flex items-center space-x-6">
        <select
          value={selectedCity}
          onChange={(e) => setSelectedCity(e.target.value)}
          className="bg-slate-800 p-2 rounded text-white border border-slate-700"
        >
          {Object.keys(CITIES).map(key => (
            <option key={key} value={key} className="text-black">{CITIES[key].name}</option>
          ))}
        </select>

        <a href="#" className="hover:text-yellow-400">Rides</a>
        <a href="#" className="hover:text-yellow-400">Bolt+ Pro</a>

        <button className="bg-yellow-400 text-slate-900 px-4 py-2 rounded-full font-bold">
          Get App
        </button>
      </div>

      <button className="md:hidden" onClick={() => setShowMobileMenu(!showMobileMenu)}>
        {showMobileMenu ? <X /> : <Menu />}
      </button>
    </div>

    {showMobileMenu && (
      <div className="md:hidden bg-slate-800 p-4 space-y-3">
        <select
          value={selectedCity}
          onChange={(e) => setSelectedCity(e.target.value)}
          className="w-full bg-slate-700 p-2 rounded text-white"
        >
          {Object.keys(CITIES).map(key => (
            <option key={key} value={key}>{CITIES[key].name}</option>
          ))}
        </select>

        <a href="#" className="block text-white">Rides</a>
        <a href="#" className="block text-white">Bolt+ Pro</a>
      </div>
    )}
  </nav>
);

/* ----------------------------------------------------
   BRAND POSITIONING SECTION (NEW)
---------------------------------------------------- */

const BrandPositioning = () => (
  <section className="py-24 bg-white">
    <div className="max-w-5xl mx-auto px-4 text-center">
      <h2 className="text-4xl font-bold mb-6 text-slate-900">
        Clean, Quick & Affordable Urban Mobility
      </h2>
      <p className="text-lg text-slate-600 leading-relaxed max-w-3xl mx-auto">
        Bolt exists to solve the 8 km problem — short-distance trips that are too far to walk,
        too expensive for autos, and too inconvenient for bike-taxis. Our dockless electric
        scooters enable fast, affordable and sustainable mobility for millions of Indians
        navigating dense urban cities.
      </p>

      <div className="grid md:grid-cols-3 gap-8 mt-12">
        <div className="p-6 bg-slate-50 rounded-xl shadow-sm border">
          <Zap className="w-10 h-10 text-yellow-500 mx-auto mb-4" />
          <h3 className="font-bold text-lg mb-2">Why Short-Distance?</h3>
          <p className="text-slate-600 text-sm">
            70% of city trips in India are under 8 km — yet mobility solutions remain inefficient.
            Bolt directly targets this gap.
          </p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow-sm border">
          <TrendingUp className="w-10 h-10 text-indigo-500 mx-auto mb-4" />
          <h3 className="font-bold text-lg mb-2">Not Too Cheap, Not Premium</h3>
          <p className="text-slate-600 text-sm">
            Bolt avoids the extremes: cheaper than autos for short distances, but more convenient
            and flexible than public transport.
          </p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow-sm border">
          <MapPin className="w-10 h-10 text-green-500 mx-auto mb-4" />
          <h3 className="font-bold text-lg mb-2">City-Aware Pricing</h3>
          <p className="text-slate-600 text-sm">
            Every city has unique economics — students, IT hubs, tourism zones. Bolt adapts its
            pricing to match real-world demand.
          </p>
        </div>
      </div>
    </div>
  </section>
);
/* ----------------------------------------------------
   CUSTOMER SEGMENTS SECTION (EXHIBIT 1)
---------------------------------------------------- */

const CustomerSegments = () => (
  <section className="py-24 bg-slate-50">
    <div className="max-w-6xl mx-auto px-4">
      <h2 className="text-4xl font-bold text-center mb-12">Who We Serve</h2>

      <div className="grid md:grid-cols-3 gap-8">
        {/* Students */}
        <div className="p-6 bg-white rounded-xl shadow-md border">
          <GraduationCap className="w-10 h-10 text-indigo-600 mb-4" />
          <h3 className="font-bold text-xl mb-2">Students</h3>
          <p className="text-slate-600 text-sm mb-4">
            Short rides to coaching and college, usually under 4 km. Highly price-sensitive.
          </p>
          <p className="text-indigo-600 font-bold text-sm">Willingness to Pay: ₹400–₹600/mo</p>
        </div>

        {/* Office Commuters */}
        <div className="p-6 bg-white rounded-xl shadow-md border">
          <Briefcase className="w-10 h-10 text-blue-600 mb-4" />
          <h3 className="font-bold text-xl mb-2">Office Commuters</h3>
          <p className="text-slate-600 text-sm mb-4">
            First–last mile commuting to metro, office & tech parks. Medium price sensitivity.
            High reliability needs.
          </p>
          <p className="text-blue-600 font-bold text-sm">WTP: ₹900–₹1,400/mo</p>
        </div>

        {/* Tourists */}
        <div className="p-6 bg-white rounded-xl shadow-md border">
          <MapPin className="w-10 h-10 text-green-600 mb-4" />
          <h3 className="font-bold text-xl mb-2">Tourists & Casual Users</h3>
          <p className="text-slate-600 text-sm mb-4">
            Sightseeing, city exploration, occasional usage. Low-medium price sensitivity.
          </p>
          <p className="text-green-600 font-bold text-sm">Cluster Price: ₹800–₹1,200</p>
        </div>
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   COMPETITOR COMPARISON SECTION (EXHIBIT 3)
---------------------------------------------------- */

const CompetitorComparison = () => (
  <section className="py-24 bg-white">
    <div className="max-w-6xl mx-auto px-4">
      <h2 className="text-4xl font-bold text-center mb-12">How Bolt Compares</h2>

      <div className="overflow-x-auto">
        <table className="w-full border-collapse text-left">
          <thead>
            <tr className="bg-slate-100">
              <th className="p-4 border">City</th>
              <th className="p-4 border">Competitor</th>
              <th className="p-4 border">Product Type</th>
              <th className="p-4 border">Pricing</th>
            </tr>
          </thead>

          <tbody>
            <tr>
              <td className="p-4 border">Indore</td>
              <td className="p-4 border">Local Rentals</td>
              <td className="p-4 border">Daily Scooter Rentals</td>
              <td className="p-4 border">₹300–₹350/day</td>
            </tr>
            <tr className="bg-slate-50">
              <td className="p-4 border">Pune</td>
              <td className="p-4 border">ZoomRide</td>
              <td className="p-4 border">E-bike Sharing</td>
              <td className="p-4 border">₹8 unlock + ₹5/min</td>
            </tr>
            <tr>
              <td className="p-4 border">Jaipur</td>
              <td className="p-4 border">RideGo</td>
              <td className="p-4 border">Tourist Scooters</td>
              <td className="p-4 border">₹99/20 min • ₹199/hr</td>
            </tr>
            <tr className="bg-slate-50">
              <td className="p-4 border">Bengaluru</td>
              <td className="p-4 border">Multiple (Taxi/Bikes)</td>
              <td className="p-4 border">Bike Taxi / Metro</td>
              <td className="p-4 border">₹30 base + ₹8–₹10/km</td>
            </tr>
          </tbody>
        </table>
      </div>

      <p className="text-center text-slate-600 mt-6">
        Bolt positions itself between auto-rickshaws and long-term rentals — faster, cleaner, and more flexible.
      </p>
    </div>
  </section>
);


/* ----------------------------------------------------
   PRICING STRATEGY EXPLANATION
---------------------------------------------------- */

const PricingStrategy = () => (
  <section className="py-24 bg-slate-50">
    <div className="max-w-5xl mx-auto px-4 text-center">
      <h2 className="text-4xl font-bold mb-6">How We Price Rides</h2>
      <p className="text-lg text-slate-600 max-w-3xl mx-auto">
        Bolt’s pricing blends simplicity, fairness, and city-specific optimisation.
        We balance customer affordability with sustainable unit economics.
      </p>

      <div className="grid md:grid-cols-3 gap-8 mt-12">
        <div className="p-6 bg-white rounded-xl shadow border">
          <Clock className="w-10 h-10 text-indigo-600 mx-auto mb-3" />
          <h3 className="font-bold mb-2">Per-Minute Pricing</h3>
          <p className="text-sm text-slate-600">
            Ideal for casual riders. Simple unlock fee + per-minute rate.
          </p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <TrendingUp className="w-10 h-10 text-green-600 mx-auto mb-3" />
          <h3 className="font-bold mb-2">Subscription Value</h3>
          <p className="text-sm text-slate-600">
            Heavy users save money through Bolt+ Pro passes.
          </p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <AlertTriangle className="w-10 h-10 text-red-500 mx-auto mb-3" />
          <h3 className="font-bold mb-2">Dynamic Demand Pricing</h3>
          <p className="text-sm text-slate-600">
            Surge only when demand spikes—kept fair and transparent.
          </p>
        </div>
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   SUBSCRIPTION VALUE MAPPING SECTION
---------------------------------------------------- */

const SubscriptionValue = ({ cityName }) => (
  <section className="py-24 bg-white">
    <div className="max-w-6xl mx-auto px-4">
      <h2 className="text-4xl font-bold text-center mb-10">Which Plan Is Right For You?</h2>

      <div className="grid md:grid-cols-3 gap-10">
        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-2">Students</h3>
          <p className="text-slate-600 mb-4 text-sm">
            Short frequent rides → Student Lite gives predictable monthly cost.
          </p>
          <p className="font-bold text-indigo-600 text-lg">₹499/mo*</p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-2">Daily Commuters</h3>
          <p className="text-slate-600 mb-4 text-sm">
            High ride frequency → Commuter Pass gives biggest savings.
          </p>
          <p className="font-bold text-blue-600 text-lg">₹999/mo*</p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-2">Tourists</h3>
          <p className="text-slate-600 mb-4 text-sm">
            Visiting for a few days → Tourist Flex gives flexibility.
          </p>
          <p className="font-bold text-green-600 text-lg">₹299/week</p>
        </div>
      </div>

      <p className="text-center text-xs text-slate-500 mt-6">
        *Prices vary by city such as Indore ₹449, Jaipur ₹499, Pune ₹549, Bengaluru ₹599.
      </p>
    </div>
  </section>
);


/* ----------------------------------------------------
   PARTNERSHIPS & BUNDLES SECTION (EXHIBIT 5)
---------------------------------------------------- */

const Partnerships = () => (
  <section className="py-24 bg-slate-50">
    <div className="max-w-6xl mx-auto px-4">
      <h2 className="text-4xl font-bold text-center mb-12">Partnerships & Smart Bundles</h2>

      <div className="grid md:grid-cols-2 gap-10">
        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-3">University Tie-Ups</h3>
          <p className="text-sm text-slate-600">
            Special low-cost passes for large campuses. Colleges can subsidise rides for students.
          </p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-3">Corporate Commuter Plans</h3>
          <p className="text-sm text-slate-600">
            Companies can offer Bolt as a mobility benefit for employees.
          </p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-3">Weekend Explorer Pass</h3>
          <p className="text-sm text-slate-600">
            One-time 180-minute weekend bundle for leisure riders.
          </p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-xl mb-3">Morning Pass</h3>
          <p className="text-sm text-slate-600">
            Unlimited unlocks from 7–11 AM — ideal for office rush hours.
          </p>
        </div>
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   FAIR PRICING POLICY SECTION (EXHIBIT 6)
---------------------------------------------------- */

const FairPricingPolicy = () => (
  <section className="py-24 bg-white">
    <div className="max-w-6xl mx-auto px-4 text-center">
      <h2 className="text-4xl font-bold mb-8">Our Fair Pricing Promise</h2>

      <div className="grid md:grid-cols-3 gap-10 mt-10">

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <h3 className="font-bold mb-2">Transparent Discounts</h3>
          <p className="text-sm text-slate-600">
            First-month offers, referral credits, and off-peak discounts — always clearly shown.
          </p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <h3 className="font-bold mb-2">Segmented Pricing</h3>
          <p className="text-sm text-slate-600">
            Students, corporate employees, and tourists get tailored offers.
          </p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <h3 className="font-bold mb-2">Responsible Surge</h3>
          <p className="text-sm text-slate-600">
            Surge pricing only in peak hours or extreme demand — capped & regulated.
          </p>
        </div>
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   SUSTAINABILITY SECTION
---------------------------------------------------- */

const Sustainability = () => (
  <section className="py-24 bg-slate-50">
    <div className="max-w-5xl mx-auto px-4 text-center">
      <h2 className="text-4xl font-bold mb-6">Built for a Cleaner Tomorrow</h2>
      <p className="text-lg text-slate-600 max-w-3xl mx-auto">
        Every Bolt scooter replaces dozens of short-distance fuel rides.
        Cleaner air, quieter roads, and a greener city — one ride at a time.
      </p>

      <div className="grid md:grid-cols-3 gap-8 mt-12">
        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold mb-2 text-green-600">85% Less Emissions</h3>
          <p className="text-sm text-slate-600">vs petrol two-wheelers.</p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold mb-2 text-green-600">Zero Tailpipe Pollution</h3>
          <p className="text-sm text-slate-600">Clean, silent electric mobility.</p>
        </div>

        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold mb-2 text-green-600">Efficient Charging Ops</h3>
          <p className="text-sm text-slate-600">Optimized battery swapping reduces waste.</p>
        </div>
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   SAFETY & COMPLIANCE SECTION
---------------------------------------------------- */

const SafetyCompliance = () => (
  <section className="py-24 bg-white">
    <div className="max-w-6xl mx-auto px-4 text-center">
      <h2 className="text-4xl font-bold mb-8">Safety First, Always</h2>

      <div className="grid md:grid-cols-3 gap-8 mt-12">
        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <Shield className="w-10 h-10 text-indigo-600 mx-auto mb-3" />
          <h3 className="font-bold mb-2">Insurance Included</h3>
          <p className="text-sm text-slate-600">Every ride comes with accident protection.</p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <MapPin className="w-10 h-10 text-green-500 mx-auto mb-3" />
          <h3 className="font-bold mb-2">Safe Parking Zones</h3>
          <p className="text-sm text-slate-600">Park only in approved locations across the city.</p>
        </div>

        <div className="p-6 bg-slate-50 rounded-xl shadow border">
          <AlertTriangle className="w-10 h-10 text-red-500 mx-auto mb-3" />
          <h3 className="font-bold mb-2">City-Level Compliance</h3>
          <p className="text-sm text-slate-600">
            Bolt operates under local mobility and e-scooter regulations.
          </p>
        </div>
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   CITY INSIGHTS SECTION — INDIVIDUAL CITY STRATEGY
---------------------------------------------------- */

const CityInsights = () => (
  <section className="py-24 bg-slate-50">
    <div className="max-w-6xl mx-auto px-4">
      <h2 className="text-4xl font-bold text-center mb-12">City-Wise Insights</h2>

      <div className="grid md:grid-cols-2 gap-10">

        {/* Indore */}
        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-2xl mb-4">Indore</h3>
          <p className="text-sm text-slate-600 mb-3">
            Student-heavy city → highest price sensitivity.
          </p>
          <ul className="text-sm text-slate-600 list-disc ml-6 space-y-1">
            <li>Pilot launch city with strong student ridership.</li>
            <li>Majority rides are 5–7 min; cost sensitivity is high.</li>
            <li>Low-cost Student Lite plan performs best here.</li>
          </ul>
        </div>

        {/* Jaipur */}
        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-2xl mb-4">Jaipur</h3>
          <p className="text-sm text-slate-600 mb-3">
            Tourist + commuter mix.
          </p>
          <ul className="text-sm text-slate-600 list-disc ml-6 space-y-1">
            <li>High tourist demand → flexible passes perform well.</li>
            <li>Casual riders prefer simple per-minute pricing.</li>
            <li>Opportunity for weekend and sightseeing bundles.</li>
          </ul>
        </div>

        {/* Pune */}
        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-2xl mb-4">Pune</h3>
          <p className="text-sm text-slate-600 mb-3">
            Students + IT professionals → early adopters.
          </p>
          <ul className="text-sm text-slate-600 list-disc ml-6 space-y-1">
            <li>Tech-savvy users accept subscription products quickly.</li>
            <li>High competition from ZoomRide and bike rentals.</li>
            <li>Best market to test experimental bundles.</li>
          </ul>
        </div>

        {/* Bengaluru */}
        <div className="p-6 bg-white rounded-xl shadow border">
          <h3 className="font-bold text-2xl mb-4">Bengaluru</h3>
          <p className="text-sm text-slate-600 mb-3">
            Premium market with heavy office commuting.
          </p>
          <ul className="text-sm text-slate-600 list-disc ml-6 space-y-1">
            <li>Customers value time more than cost → can support premium pricing.</li>
            <li>Dynamic pricing acceptable during peak hours.</li>
            <li>Perfect market for commuter pass penetration.</li>
          </ul>
        </div>

      </div>
    </div>
  </section>
);
/* ----------------------------------------------------
   ROI CALCULATOR (Your Existing Component)
---------------------------------------------------- */

const ROICalculator = ({ cityKey }) => {
  const city = CITIES[cityKey];
  const [rides, setRides] = useState(10);
  const [duration, setDuration] = useState(12);

  const monthlyPayGo = (rides * 4) * (city.unlock + duration * city.baseRate);
  const subscriptionCost = city.commuter;
  const savings = monthlyPayGo - subscriptionCost;

  return (
    <div className="bg-white rounded-xl p-6 shadow-lg border">
      <h3 className="font-bold text-lg flex items-center mb-4">
        <Calculator className="w-5 h-5 text-indigo-600 mr-2" />
        ROI Calculator
      </h3>

      <label className="text-sm font-medium">Rides per week: {rides}</label>
      <input
        type="range"
        min="1"
        max="30"
        value={rides}
        onChange={(e) => setRides(parseInt(e.target.value))}
        className="w-full"
      />

      <label className="text-sm font-medium mt-4">Avg Duration: {duration} min</label>
      <input
        type="range"
        min="5"
        max="45"
        value={duration}
        onChange={(e) => setDuration(parseInt(e.target.value))}
        className="w-full"
      />

      <div className="mt-4 p-3 bg-indigo-50 rounded-lg">
        <p className="text-sm text-slate-600">Monthly Savings</p>
        <p className="text-2xl font-bold">
          {savings > 0 ? `₹${Math.round(savings)}` : "No Savings"}
        </p>
      </div>
    </div>
  );
};


/* ----------------------------------------------------
   LOCATIONS GRID (Your Existing Component)
---------------------------------------------------- */

const LocationsGrid = ({ selectedCity, setSelectedCity }) => (
  <section className="py-20 bg-white border-t border-slate-200">
    <div className="max-w-7xl mx-auto px-4">
      <h2 className="text-3xl font-bold mb-12 text-center">Where We Operate</h2>

      <div className="grid md:grid-cols-4 gap-6">
        {Object.entries(CITIES).map(([key, city]) => (
          <div
            key={key}
            onClick={() => setSelectedCity(key)}
            className="cursor-pointer p-6 bg-slate-50 rounded-xl shadow hover:shadow-xl border hover:border-indigo-300 transition"
          >
            <div className="flex items-center space-x-2 mb-3">
              {city.icon}
              <h3 className="font-bold text-lg">{city.name}</h3>
            </div>

            <p className="text-sm text-slate-600 mb-3">{city.description}</p>

            {selectedCity === key && (
              <span className="text-xs px-3 py-1 bg-indigo-200 text-indigo-700 rounded-full">
                Selected
              </span>
            )}
          </div>
        ))}
      </div>
    </div>
  </section>
);


/* ----------------------------------------------------
   PRICING PLANS SECTION (Your Existing Component)
---------------------------------------------------- */

const PricingCard = ({ plan, cityData }) => {
  const price =
    plan.fixedPrice || (plan.id === "student" ? cityData.studentLite : cityData.commuter);

  return (
    <div className="border p-6 rounded-xl shadow hover:shadow-xl transition bg-white relative">
      {plan.popular && (
        <span className="absolute top-0 right-0 bg-indigo-600 text-white px-3 py-1 text-xs rounded-bl-xl">
          MOST POPULAR
        </span>
      )}

      <div className={`w-12 h-12 rounded-xl flex items-center justify-center mb-4 ${plan.color}`}>
        {plan.icon}
      </div>

      <h3 className="text-xl font-bold mb-1">{plan.title}</h3>
      <p className="text-sm text-slate-600 mb-4">{plan.desc}</p>

      <p className="text-3xl font-bold">₹{price}</p>
      <p className="text-xs text-slate-400">{plan.fixedPrice ? "/week" : "/month"}</p>
    </div>
  );
};


/* ----------------------------------------------------
   ADMIN PANEL (Your Existing Component)
---------------------------------------------------- */

const AdminPanel = ({ isSurge, setIsSurge, cityKey }) => {
  const city = CITIES[cityKey];
  return (
    <div className="fixed bottom-4 right-4 z-50">
      <div className="bg-slate-900 text-white p-4 rounded-xl shadow-2xl border border-slate-700 w-72">
        <div className="flex items-center justify-between mb-3">
          <h4 className="font-bold text-sm uppercase tracking-wider text-slate-400">
            Admin Control
          </h4>
          <span className="text-xs bg-slate-800 px-2 py-1 rounded text-slate-300">
            {city.name}
          </span>
        </div>

        <div className="flex items-center justify-between p-3 bg-slate-800 rounded-lg">
          <div className="flex items-center space-x-2">
            <TrendingUp className={`w-4 h-4 ${isSurge ? "text-red-500" : "text-slate-400"}`} />
            <span className="text-sm font-medium">Dynamic Surge</span>
          </div>
          <button
            onClick={() => setIsSurge(!isSurge)}
            className={`relative inline-flex h-6 w-11 items-center rounded-full ${isSurge ? "bg-red-500" : "bg-slate-600"
              }`}
          >
            <span
              className={`inline-block h-4 w-4 transform rounded-full bg-white transition ${isSurge ? "translate-x-6" : "translate-x-1"
                }`}
            />
          </button>
        </div>
      </div>
    </div>
  );
};


/* ----------------------------------------------------
   MAIN APP — INTEGRATE ALL SECTIONS
---------------------------------------------------- */

export default function App() {
  const [selectedCity, setSelectedCity] = useState("BENGALURU");
  const [showMobileMenu, setShowMobileMenu] = useState(false);
  const [isSurge, setIsSurge] = useState(false);

  const cityData = CITIES[selectedCity];

  return (
    <div className="min-h-screen bg-white">
      {/* NAVIGATION */}
      <Header
        selectedCity={selectedCity}
        setSelectedCity={setSelectedCity}
        showMobileMenu={showMobileMenu}
        setShowMobileMenu={setShowMobileMenu}
      />

      {/* HERO SECTION */}
      <section className="py-20 bg-slate-50">
        <div className="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h1 className="text-5xl font-extrabold mb-6 leading-tight">
              Clean, quick rides under <span className="text-indigo-600">8 km</span>.
            </h1>
            <p className="text-lg text-slate-600 mb-6">
              Beat traffic in {cityData.name}. Unlock for ₹{cityData.unlock}, ride at{" "}
              {isSurge ? (
                <span className="text-red-500 font-bold">
                  ₹{(cityData.baseRate * 1.5).toFixed(2)}
                </span>
              ) : (
                <span className="font-bold">₹{cityData.baseRate}</span>
              )}
              /min.
            </p>

            <button className="bg-slate-900 text-white px-8 py-4 rounded-full flex items-center font-bold">
              Start Riding
              <ChevronRight className="ml-2" />
            </button>
          </div>

          {/* ROI Calculator */}
          <ROICalculator cityKey={selectedCity} />
        </div>
      </section>

      {/* BRAND STRATEGIC SECTIONS */}
      <BrandPositioning />
      <CustomerSegments />
      <CompetitorComparison />
      <PricingStrategy />
      <SubscriptionValue cityName={selectedCity} />
      <Partnerships />
      <FairPricingPolicy />
      <Sustainability />
      <SafetyCompliance />
      <CityInsights />

      {/* LOCATIONS */}
      <LocationsGrid selectedCity={selectedCity} setSelectedCity={setSelectedCity} />

      {/* PRICING PLANS */}
      <section className="py-24 bg-white">
        <div className="max-w-7xl mx-auto px-4">
          <h2 className="text-4xl font-bold text-center mb-12">
            Pricing That Fits Your Life
          </h2>

          <div className="grid md:grid-cols-3 gap-8">
            {SUBSCRIPTIONS.map((plan) => (
              <PricingCard key={plan.id} plan={plan} cityData={cityData} />
            ))}
          </div>
        </div>
      </section>

      {/* SALES CTA */}
      <section className="bg-indigo-900 text-white py-20 text-center">
        <h2 className="text-3xl font-bold mb-4">Partner With Us</h2>
        <p className="text-indigo-200 max-w-xl mx-auto mb-6">
          Universities and corporates can unlock exclusive mobility solutions.
        </p>
        <button className="bg-white text-indigo-900 px-8 py-3 rounded-full font-bold">
          Contact Sales
        </button>
      </section>

      {/* ADMIN PANEL (DEMO) */}
      <AdminPanel isSurge={isSurge} setIsSurge={setIsSurge} cityKey={selectedCity} />
    </div>
  );
}

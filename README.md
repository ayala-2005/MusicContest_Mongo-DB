# 🎵 Religious Singing Competition Database - MongoDB Project

A comprehensive MongoDB database project for managing religious singing competitions, including participants, judges, songs, and competition details.

## 📚 Project Overview

This project demonstrates practical MongoDB database design and implementation for a religious singing competition management system. It includes multiple collections with relationships, complex queries, and aggregation pipelines.

### Purpose
The database system manages:
- **Competitions** - Religious singing competitions across Israel
- **Participants** - Singers with ratings and contact information
- **Judges** - Competition judges with seniority levels
- **Songs** - Religious songs with genres and metadata

## 🗄️ Database Structure

### Collections

#### 1. Competitions Collection
Stores competition events with details and participant lists.

**Fields:**
- `competitionId` - Unique competition identifier
- `competitionName` - Name of the competition
- `date` - Competition date
- `location` - City where competition takes place
- `description` - Competition description
- `participants` - Array of participant names

**Sample Competitions:**
- Shira Festival (Jerusalem)
- Nigun Challenge (Bnei Brak)
- Kumzits Night (Safed)
- Prayer Song Contest (Haifa)
- Melody of Faith (Modi'in)

#### 2. Participants Collection
Contains singer information and ratings.

**Fields:**
- `firstName` - Participant's first name
- `lastName` - Participant's last name
- `age` - Participant's age
- `city` - Home city
- `phone` - Contact phone number
- `email` - Email address
- `rating` - Performance rating (1-5 scale)

**Statistics:**
- 15 participants total
- Cities: Jerusalem, Bnei Brak, Ashdod, Safed, Haifa, and more
- Ratings range: 4.2 - 4.8

#### 3. Judges Collection
Information about competition judges.

**Fields:**
- `_id` - Judge ID (001-010)
- `firstName` - Judge's first name
- `lastName` - Judge's last name
- `phoneNumber` - Contact phone
- `seniority` - Years of experience (1-8)

#### 4. Songs Collection
Catalog of religious songs used in competitions.

**Fields:**
- `_id` - Song ID (001-010)
- `name` - Song name (Hebrew)
- `genre` - Song genre/category
- `creativeYear` - Year composed
- `songLength` - Duration in seconds

**Song Genres:**
- Soft Nigun
- Modern Prayer
- Hasidic Nigun
- Shabbat Welcoming
- Jerusalem Song
- Devotional Song
- Deep Soul
- Selichot (Forgiveness)

## 🔍 Query Examples

### Basic Queries (שאילתות)

The project includes various query examples:

#### 1. Find with Multiple Conditions
```javascript
// Find participants from Jerusalem, over age 16, with rating > 4
db.participant.find({
  city: "Jerusalem",
  age: {$gt: 16},
  rating: {$gt: 4}
})
```

#### 2. Find with Array Field Check
```javascript
// Query based on array data
db.participant.find({
  // Array field validation
})
```

#### 3. Find with Date Condition
```javascript
// Query based on date fields
db.competitions.find({
  date: {$gte: "2025-07-01"}
})
```

#### 4. Update Single Document
```javascript
// Update one document by condition
db.participant.updateOne(
  {firstName: "Moshe"},
  {$set: {rating: 4.9}}
)
```

#### 5. Update Multiple Documents
```javascript
// Update multiple documents matching criteria
db.participant.updateMany(
  {city: "Jerusalem"},
  {$inc: {rating: 0.1}}
)
```

#### 6. Delete Document
```javascript
// Delete a document
db.participant.deleteOne({email: "example@mail.com"})
```

### Aggregation Pipelines (aggregate)

Advanced queries using MongoDB aggregation framework:

#### 1. Display Names and Ratings (Sorted)
```javascript
// Show participant names and ratings, sorted by rating (high to low)
db.participant.aggregate([
  {
    $project: {
      firstName: 1,
      lastName: 1,
      rating: 1
    }
  },
  {
    $sort: { rating: -1 }
  }
])
```

#### 2. Participants by Competition
```javascript
// Show competition details with participant information, sorted by first name
db.competitions.aggregate([
  {
    $lookup: {
      from: "participant",
      localField: "participants",
      foreignField: "firstName",
      as: "participantDetails"
    }
  },
  {
    $sort: { "participantDetails.firstName": 1 }
  }
])
```

#### 3. Participants Summary by City
```javascript
// Summarize participants by city with average rating
// Top 5 cities by average rating (high to low)
db.participant.aggregate([
  {
    $group: {
      _id: "$city",
      count: { $sum: 1 },
      avgRating: { $avg: "$rating" }
    }
  },
  {
    $sort: { avgRating: -1 }
  },
  {
    $limit: 5
  }
])
```

#### 4. Count Competitions by City
```javascript
// Count all competitions happening in a specific city
db.competitions.aggregate([
  {
    $match: { location: "Jerusalem" }
  },
  {
    $count: "totalCompetitions"
  }
])
```

## 🛠️ Technologies Used

- **MongoDB** - NoSQL document database
- **MongoDB Shell** - Command-line interface for database operations
- **MongoDB Compass** (optional) - GUI for database visualization

## 📦 Installation & Setup

### Prerequisites
- MongoDB installed (version 4.0+)
- MongoDB Shell (mongosh)

### Step 1: Start MongoDB
```bash
# Start MongoDB service
mongod

# Or if using mongosh
mongosh
```

### Step 2: Create Database
```javascript
// Switch to or create the database
use singing_competition_db
```

### Step 3: Import Collections

Navigate to the `collections` folder and run each insert command:

```bash
# Import competitions
mongosh < collections/competition.txt

# Import participants
mongosh < collections/participant.txt

# Import judges
mongosh < collections/judge.txt

# Import songs
mongosh < collections/song.txt
```

### Step 4: Create Indexes

For better query performance:
```javascript
// Create index on participant city and age
db.participant.createIndex({ city: 1, age: 1 })

// Create index on competition date
db.competitions.createIndex({ date: 1 })

// Create index on participant rating
db.participant.createIndex({ rating: -1 })
```

## 📁 Project Structure

```
mongo_project/
├── collections/           # Data insertion scripts
│   ├── competition.txt   # Competition data (5 competitions)
│   ├── participant.txt   # Participant data (15 participants)
│   ├── judge.txt         # Judge data (10 judges)
│   └── song.txt          # Song catalog (10 songs)
│
├── שאילתות/              # Basic queries (Hebrew)
│   ├── Find with array check
│   ├── Find with date condition
│   ├── Find with 3+ conditions
│   ├── Update single document
│   ├── Update multiple documents
│   └── Delete document
│
└── aggregate/            # Aggregation pipelines (Hebrew)
    ├── Sort by rating
    ├── Participants by competition
    ├── City summary statistics
    └── Count competitions by location
```

## 🎯 Key Features

### Data Management
- ✅ Multiple related collections
- ✅ Embedded documents (participants in competitions)
- ✅ Reference relationships
- ✅ Proper indexing for performance

### Query Operations
- ✅ CRUD operations (Create, Read, Update, Delete)
- ✅ Complex find queries with multiple conditions
- ✅ Array field queries
- ✅ Date-based filtering

### Advanced Features
- ✅ Aggregation pipelines
- ✅ Data grouping and statistics
- ✅ Sorting and limiting results
- ✅ Lookup operations (joins)
- ✅ Projection and field selection

## 📊 Sample Data Statistics

### Competitions
- Total: 5 competitions
- Locations: Jerusalem, Bnei Brak, Safed, Haifa, Modi'in
- Time range: June 2025 - October 2025

### Participants
- Total: 15 participants
- Average rating: 4.53
- Age range: 27-45 years
- Cities represented: 10 different cities

### Judges
- Total: 10 judges
- Seniority range: 1-8 years
- All with Israeli phone numbers

### Songs
- Total: 10 religious songs
- Years: 1975-2012
- Genres: 8 different categories
- Average length: ~210 seconds

## 🔐 Data Validation

The collections implement proper data types and validation:
- **Strings** - Names, emails, phone numbers
- **Numbers** - Ages, ratings, seniority
- **Dates** - Competition dates (ISO format)
- **Arrays** - Participant lists in competitions

## 🚀 Usage Examples

### Query High-Rated Participants
```javascript
db.participant.find({rating: {$gte: 4.6}}).sort({rating: -1})
```

### Find Upcoming Competitions
```javascript
db.competitions.find({date: {$gte: new Date().toISOString().split('T')[0]}})
```

### Get Participants from Specific City
```javascript
db.participant.find({city: "Jerusalem"})
```

### Calculate Average Rating by City
```javascript
db.participant.aggregate([
  {$group: {
    _id: "$city",
    avgRating: {$avg: "$rating"},
    count: {$sum: 1}
  }},
  {$sort: {avgRating: -1}}
])
```

## 📝 Learning Outcomes

This project demonstrates proficiency in:

### MongoDB Fundamentals
- Database and collection creation
- Document insertion and structure
- Data types and validation
- Index creation and usage

### Query Skills
- Find operations with filters
- Update operations (single and multiple)
- Delete operations
- Array queries
- Date queries

### Advanced Concepts
- Aggregation framework
- Pipeline stages ($match, $group, $project, $sort)
- Lookup operations (MongoDB joins)
- Data analysis and statistics
- Performance optimization with indexes

## 🔄 Future Enhancements

Potential improvements:
- [ ] Add competition results collection
- [ ] Implement scoring system
- [ ] Add participant photos/media
- [ ] Competition scheduling system
- [ ] Judge assignment to competitions
- [ ] Song-to-competition relationships
- [ ] Historical performance tracking
- [ ] Rating system with reviews
- [ ] Email notification system
- [ ] Backend API integration (Node.js/Express)
- [ ] Frontend dashboard for management

## 🐛 Common Issues & Solutions

### Connection Issues
```bash
# If MongoDB won't start
sudo systemctl start mongodb

# Check MongoDB status
sudo systemctl status mongodb
```

### Import Errors
```bash
# If insertMany fails, try inserting one at a time
# Or check for duplicate _id values
```

### Query Optimization
```bash
# Check if indexes are being used
db.participant.find({city: "Jerusalem"}).explain("executionStats")
```

## 📚 Additional Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Aggregation Pipeline Guide](https://docs.mongodb.com/manual/aggregation/)
- [MongoDB University](https://university.mongodb.com/)
- [Query Operators Reference](https://docs.mongodb.com/manual/reference/operator/query/)

## 📄 License

This project is created for educational purposes as part of MongoDB database learning.

## 👥 Contributing

This is a learning project, but suggestions and improvements are welcome!

## 📧 Contact

For questions or feedback about this project:
- GitHub: [ayala-2005](https://github.com/ayala-2005)

---

**Note**: This project focuses on MongoDB database design, querying, and aggregation. The Hebrew file names reflect the original language of the query descriptions. All queries are documented in both Hebrew and English for clarity.

🎵 **Religious Singing Competition Database** - Demonstrating MongoDB skills through a practical, culturally relevant application.

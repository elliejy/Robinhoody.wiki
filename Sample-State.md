```javascript
{
  entities: {
     users: {
      1: {
          id: 1, 
          userame: 'fancybanker',
          name: 'Elliot Humph', 
       }, 
      2: {
          id: 2, 
          username: 'harold', 
          name: 'Ryan Mapa', 
       },
      3: {
          id: 3, 
          username: 'bronil',
          name: 'Ronil Stach',
      },
     companies: {
       1: {
           id: 1, 
           companyName: 'Tesla', 
           ticker: 'TSLA', 
           about: 'Tesla, Inc. engages in the design, development, manufacture, and sale of fully electric 
                  vehicles, energy generation and storage systems. It also provides vehicle service centers, 
                  supercharger station, and self-driving capability.',
       
        },
       2: {
           id: 2, 
           companyName: 'Netflix', 
           ticker: 'NFLX', 
           about: 'Netflix, Inc. Common Stock, also called Netflix, is an Internet subscription service company, 
                  which provides subscription service streaming movies and television episodes over the Internet 
                  and sending DVDs by mail.',
        },
       3: {
           id: 3, 
           companyName: 'Apple', 
           ticker: 'AAPL', 
           about: 'Apple, Inc. engages in the design, manufacture, marketing of mobile communication, media 
                 devices, personal computers, and portable digital music players. It operates through the 
                 following geographical segments: Americas, Europe, Greater China, Japan, and Rest of Asia 
                 Pacific.',
        },
      watchlist:{
        1: {
            id: 1, 
            companyId: 3, 
            userId: 1, 
         }, 
        2: {
            id: 2, 
            companyId: 2, 
            userId: null, 
         },
        3: {
            id: 3,
            companyId: 1, 
            userId: 1, 
        },
    }ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```
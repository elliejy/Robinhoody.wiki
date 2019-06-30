```javascript
{
  entities: {
     users: {
      1: {
          id: 1, 
          username: 'fancybanker',
          name: 'Elliot Humph', 
          session_token: 'SOMNG#$^%$%#$'
       }, 
      2: {
          id: 2, 
          username: 'harold', 
          name: 'Ryan Mapa', 
          session_token: '8203JSEFJLSJF'
       },
      3: {
          id: 3, 
          username: 'bronil',
          name: 'Ronil Stach',
          session_token: 'DAJFKLaDJFKLAD'
      },
     companies: {
       1: {
           id: 1, 
           company_name: 'Tesla', 
           unit_price: '$218.79',
           ticker: 'TSLA', 
           about: 'Tesla, Inc. engages in the design, development, manufacture, and sale of fully electric 
                  vehicles, energy generation and storage systems. It also provides vehicle service centers, 
                  supercharger station, and self-driving capability.',
           image_url: 'https://image.cnbcfm.com/api/v1/image/105968996-1560512715227rtx6z8x1.jpg?'
        },
       2: {
           id: 2, 
           company_name: 'Netflix', 
           unit_price: '$362.05', 
           ticker: 'NFLX', 
           about: 'Netflix, Inc. Common Stock, also called Netflix, is an Internet subscription service company, 
                  which provides subscription service streaming movies and television episodes over the Internet 
                  and sending DVDs by mail.',
           image_url: 'https://techcrunch.com/wp-content/uploads/2019/06/GettyImages-1156032510.jpg?'
        },
       3: {
           id: 3, 
           company_name: 'Apple', 
           unit_price: '$199.99',
           ticker: 'AAPL', 
           about: 'Apple, Inc. engages in the design, manufacture, marketing of mobile communication, media 
                 devices, personal computers, and portable digital music players. It operates through the 
                 following geographical segments: Americas, Europe, Greater China, Japan, and Rest of Asia 
                 Pacific.',
           image_url: 'http://uskings.us/Userfiles/Upload/images/Apple.jpg',
        },
      watchlist:{
        1: {
            id: 1, 
            company_id: 3, 
            user_id: 1, 
         }, 
        2: {
            id: 2, 
            company_id: 2, 
            user_id: null, 
         },
        3: {
            id: 3,
            company_id: 1, 
            usr_id: 1, 
        },
    }
}
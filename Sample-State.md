# Sample State
     {
	    entities: {
		    tracks: {		
                                        id: 1
					    title: “Clair de Lune”
					    description: “A beautiful work by Claude Debussy”
					    genre: “Classical”
					    comment_ids: [1,2,3]
				    }
		    comments: {
					    id: 1 
				    	    body: “This piece is so relaxing!”
					    track_id: 1
					    author_id: 1
				    }
		    users: {
				    1: { 
					    id: 1,
					    username: “iAmJohann”
					    image_url: 
    "https://upload.wikimedia.org/wikipedia/commons/6/6a/Johann_Sebastian_Bach.jpg"
					    name: “Johann Sebastian Bach”
					    location: “Leipzig, Germany”
				    2: { 
					    id: 1,
					    username: “ClaudeD”
					    image_url: 
    “https://upload.wikimedia.org/wikipedia/commons/f/f9/Claude_Debussy_ca_1908%2C_foto_av_F%C3%A9lix_Nadar.jpg”
					    name: “Claude Debussy”
				    	    location: “Paris, France”
			      }
                nowPlaying: [ {title, description, image_thumbnail, file_url},
                              {title, description, image_thumbnail, file_url},
                              {title, description, image_thumbnail, file_url}] //elements after the first are in queue 
		    }
	    ui: {
		    loading: false
		    }
	    errors: {
		    session: [“username can’t be blank”]
		    trackForm: [“song must have a title”]
		    commentForm: [“comment must have a body”]
		    }
	    session: { 
		    currentUser: {
					    username: “chopin1234”,
					    id: 10
				        }
		    }
    }
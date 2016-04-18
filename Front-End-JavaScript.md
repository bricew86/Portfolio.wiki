Welcome to the Portfolio wiki!

    var mongoose = require('mongoose');
    var Schema = mongoose.Schema;
    var personModel = new Schema({
	    _id: { type: Schema.Types.ObjectId },
	    UserId: {type: Number},
	    Name: {type: String},
	    ManagerName: {type: String},
	    ManagerGuid: {type: String},
	    O3Name: {type: String},
	    O3Guid: {type: String},
	    EMName: {type: String},
	    EMGuid: {type: String}
    });
    module.exports = mongoose.model('Person', personModel);
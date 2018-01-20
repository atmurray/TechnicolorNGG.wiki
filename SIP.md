# Configuration Options
In file /etc/config/mmpbx-global-modal.lp

    local sipnet_options = {                                                                                                  
        canEdit = true,                                                                                                       
        canAdd = true,                                                                                                        
        canDelete = true,                                                                                                     
        tableid = "sipnet",                                                                                                   
        basepath = "uci.mmpbxrvsipnet.network.",                                                                              
        sorted = "user_friendly_name",                                                                                        
    }

In file /etc/config/mmpbx-profile-modal.lp

    local sip_options = {                                                                                    
        tableid = "sip_profile",                                                                         
        basepath = "rpc.mmpbx.sip_profile.@.",              
        createMsg = T"Create new",                                               
        sorted = sort_func,                               
        canDelete = true,                         
        canAdd = true,                                                                                                     
    }  
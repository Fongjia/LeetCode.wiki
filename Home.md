Welcome to the LeetCode wiki!

Temp recording...

**438. Find All Anagrams in a String**
class Solution {
public:
    vector<int> findAnagrams(string s, string p) {
        int ssize=s.size();
        int psize=p.size();
        if(ssize<psize)
            return {};
        map<char,int> smap;
        for(auto t:string(s.begin(),s.begin()+psize)){
            if(smap.find(t)==smap.end())
                smap.insert(pair<char,int>(t,1));
            else
                smap[t]++;
        }
        map<char,int> pmap;
        for(auto t:p){
            if(pmap.find(t)==pmap.end())
                pmap.insert(pair<char,int>(t,1));
            else
                pmap[t]++;
        }
        vector<int> v;
        for(int i=1;i<ssize-psize+2;i++){
            /*for(auto t:smap)
                cout<<t.first<<":"<<t.second<<endl;
            cout<<"------------------------------------"<<endl;
            for(auto t:pmap)
                cout<<t.first<<":"<<t.second<<endl;
            cout<<"------------------end------------------"<<endl;*/
            if(smap==pmap)
                v.push_back(i-1);
            
            smap[s[i-1]]--;
            if(smap[s[i-1]]==0)
                smap.erase(s[i-1]);
            
            if(smap.find(s[i+psize-1])==smap.end())
                smap.insert(pair<char,int>(s[i+psize-1],1));
            else
                smap[s[i+psize-1]]++;
        }
        return v;
    }
};